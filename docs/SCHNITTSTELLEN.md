# Schnittstellen der Agent Factory

Stand: 20.12.2026 · Entwurf v0.1

Diese Typen sind die Verträge zwischen den Bausteinen. Wer einen Baustein baut, hält sich an sie. Wer sie ändern will, braucht ein Ticket und einen ADR. Sie sind ein Entwurf und werden im jeweiligen Baustein verfeinert. Code und Bezeichner sind englisch.

## Wer ruft wen

| Von | An | Vertrag |
|---|---|---|
| B03 Trigger | B04 Dispatcher | `FactoryEvent` |
| B04 Dispatcher | B06 Zustand | liest `TicketState` |
| B04 Dispatcher | B05 Workflow-Engine | `Decision` |
| B05 Workflow-Engine | B06 Zustand | `LockStore`, schreibt `TicketState` |
| B05 Workflow-Engine | B08 Modell-Routing | `ChooseModel` → `ModelChoice` |
| B05 Workflow-Engine | B10 Arbeitsumgebung | `WorkspaceProvider` → `Workspace` |
| B05 Workflow-Engine | B07 Agent-Runtime | `AgentTask` → `AgentResult` |
| B05 Workflow-Engine | B02 Tickets | `TicketSource` |
| B05 Workflow-Engine | B11 Code-Host | `CodeHost` |
| B05 Workflow-Engine | B12 Metriken | `RunRecord` über `MetricsSink` |

Die Workflow-Engine schreibt den `RunRecord`, weil nur sie den ganzen Kontext kennt: Ticket, Workflow, Step und Versuch. Die Agent-Runtime liefert dafür die Messwerte der Runde.

## B02 · Tickets

```ts
export type TicketStatus =
  | 'backlog'      // Idee, noch nicht bereit
  | 'refine'       // soll zerlegt werden → Workflow refine
  | 'ready'        // beschrieben und zerlegt, wartet auf Freigabe
  | 'in-progress'  // in Arbeit; mit owner 'factory' → Workflow implement
  | 'review'       // MR offen; Kommentare → Workflow feedback
  | 'done'
  | 'blocked';

export type Difficulty = 1 | 2 | 3 | 4 | 5;

export interface Ticket {
  id: string;                    // z. B. "PG-01" oder "B04-03"
  title: string;
  description: string;           // Markdown
  acceptanceCriteria: string[];
  status: TicketStatus;
  owner?: string;                // "jakob", "factory", "agent:sonnet", ...
  difficulty?: Difficulty;
  parentId?: string;
  subtaskIds: string[];
  dependsOn: string[];
  repo?: string;                 // Ziel-Repo, in dem gearbeitet wird
}

export interface SubtaskDraft {
  title: string;
  description: string;
  acceptanceCriteria: string[];
  difficulty: Difficulty;
}

export interface TicketSource {
  get(id: string): Promise<Ticket>;
  list(filter: { status?: TicketStatus; owner?: string }): Promise<Ticket[]>;
  update(id: string, patch: Partial<Pick<Ticket, 'status' | 'owner' | 'difficulty'>>): Promise<void>;
  comment(id: string, markdown: string): Promise<void>;
  createSubtasks(parentId: string, drafts: SubtaskDraft[]): Promise<string[]>; // neue IDs
}
```

## B03 · Events

```ts
export interface FactoryEvent {
  id: string;                    // eindeutig → Idempotenz
  source: 'cli' | 'poll' | 'gitlab' | 'jira' | 'schedule';
  type: 'ticket.status_changed' | 'mr.commented' | 'schedule.tick' | 'manual.run';
  ticketId?: string;
  mrId?: string;
  actor: string;                 // wer es ausgelöst hat → Loop-Prevention
  payload: Record<string, unknown>;
  occurredAt: string;            // ISO-Zeitstempel
}
```

## B04 · Dispatcher

```ts
export type WorkflowName = 'refine' | 'implement' | 'feedback' | 'capture-learnings';

export type Decision =
  | { kind: 'run'; workflow: WorkflowName; ticketId: string; reason: string }
  | { kind: 'skip'; reason: string };

// Reine Funktion: bekommt alles, was sie braucht, liest und schreibt selbst nichts.
export type Route = (event: FactoryEvent, state: TicketState | undefined) => Decision;
```

## B05 · Workflow-Engine

```ts
export interface RunContext {
  runId: string;
  ticket: Ticket;
  workspace?: Workspace;
  attempt: number;               // Durchlauf innerhalb einer Schleife
  log(message: string): void;
}

export interface Step<I, O> {
  name: string;
  run(input: I, ctx: RunContext): Promise<O>;
}

export interface WorkflowResult {
  status: 'succeeded' | 'failed' | 'needs-human';
  summary: string;               // landet im Ticket oder im MR
  runs: RunRecord[];
}

export interface Workflow {
  name: WorkflowName;
  run(ticketId: string): Promise<WorkflowResult>;
}
```

## B06 · Zustand und Locking

```ts
export interface TicketState {
  ticketId: string;
  status: TicketStatus;
  owner?: string;
  activeRunId?: string;
  attempts: Record<string, number>; // Versuche je Step
}

export interface LockStore {
  acquire(key: string, ttlSeconds: number): Promise<boolean>; // false = belegt
  release(key: string): Promise<void>;
}
```

## B07 · Agent-Runtime

```ts
export interface AgentTask {
  step: string;                  // 'refine', 'implement', ...
  skill?: string;                // Name des Skills aus B09
  prompt: string;
  model: ModelChoice;            // aus B08
  cwd: string;                   // aus B10
  allowedTools: string[];
  outputSchema?: object;         // JSON-Schema → strukturierte Antwort
  maxTurns: number;
  budgetUsd: number;
}

export interface AgentResult<T = unknown> {
  ok: boolean;
  output?: T;                    // gegen outputSchema geprüft
  text: string;                  // Klartext der Antwort
  usage: { inputTokens: number; outputTokens: number; costUsd: number };
  turns: number;
  durationMs: number;
  transcriptPath?: string;
  error?: string;
}

export interface AgentRuntime {  // Port; das Claude Agent SDK ist ein Adapter
  run<T>(task: AgentTask): Promise<AgentResult<T>>;
}
```

## B08 · Modell-Routing

```ts
export interface ModelChoice {
  model: string;                 // z. B. 'claude-sonnet-5-5'
  effort?: 'low' | 'medium' | 'high';
}

export type ChooseModel = (
  step: string,
  difficulty: Difficulty | undefined,
  attempt: number,               // ab Versuch 3 eine Modellstufe höher
) => ModelChoice;
```

## B10 · Arbeitsumgebung

```ts
export interface Workspace {
  path: string;
  branch: string;
  dispose(): Promise<void>;
}

export interface WorkspaceProvider {
  prepare(repo: string, baseBranch: string, branch: string): Promise<Workspace>;
}
```

## B11 · Code-Host

```ts
export interface MergeRequestRef { id: string; url: string }

export interface MrComment {
  id: string;
  author: string;
  body: string;
  createdAt: string;
}

export interface CodeHost {
  push(ws: Workspace): Promise<void>;
  openMergeRequest(input: {
    branch: string;
    title: string;
    body: string;
    labels: string[];
  }): Promise<MergeRequestRef>;
  comment(mrId: string, markdown: string): Promise<void>;
  listComments(mrId: string, since?: string): Promise<MrComment[]>;
  // bewusst nicht vorhanden: merge(), approve()
}
```

## B12 · Metriken

```ts
export interface RunRecord {     // eine Zeile in runs/metrics.jsonl
  runId: string;
  ticketId: string;
  workflow: WorkflowName;
  step: string;
  attempt: number;
  model: string;
  effort?: string;
  difficulty?: Difficulty;
  skillVersion?: string;
  costUsd: number;
  inputTokens: number;
  outputTokens: number;
  turns: number;
  durationMs: number;
  outcome: 'ok' | 'failed' | 'escalated';
  startedAt: string;
}

export interface MetricsSink {
  record(run: RunRecord): Promise<void>;
}
```

## Regeln für diese Verträge

- Der Kern (B04, B05) kennt nur diese Typen, nie Jira, GitLab oder das SDK direkt.
- Neue Felder sind optional, damit bestehende Adapter weiterlaufen.
- Jede Änderung braucht ein Ticket, einen ADR und eine Anpassung in dieser Datei.
