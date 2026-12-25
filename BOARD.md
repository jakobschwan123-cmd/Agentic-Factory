# Board

Stand: 25.12.2026 · Aktuelle Etappe: **0 · Fundament**

Statuswerte wie in den Tickets: `backlog` · `refine` · `ready` · `in-progress` · `review` · `done` · `blocked` (siehe [docs/TICKETS.md](docs/TICKETS.md)).

## Etappen

| Etappe | Ziel | Status |
|---|---|---|
| 0 | Fundament: Repo, Ticket-System, Regeln, Subagents | in-progress |
| 1 | Erster Skill: refine im Chat | backlog |
| 2 | Ohne Chat: refine als Skript mit Metriken | backlog |
| 3 | Gesteuert: Dispatcher, Workflows, Modell-Routing | backlog |
| 4 | GitHub: PRs und Feedback | backlog |
| 5 | Ohne Laptop: Trigger und Locks | backlog |
| 6 | Lernen: Auswertung, Loop A und B | backlog |
| 7 | Optional: Jira, Oberfläche, Factory baut Factory | backlog |

## Bausteine

| ID | Baustein | Etappe | Status | Tickets fertig/gesamt |
|---|---|---|---|---|
| [B01](tickets/B01-fundament/README.md) | Fundament & Projektsteuerung | 0 | in-progress | 3/5 |
| [B02](tickets/B02-tickets/README.md) | Ticket-Modell & Quellen | 1–2 | backlog | 0/0 |
| [B03](tickets/B03-trigger/README.md) | Trigger & Events | 2, 5 | backlog | 0/0 |
| [B04](tickets/B04-dispatcher/README.md) | Dispatcher | 3 | backlog | 0/0 |
| [B05](tickets/B05-workflow-engine/README.md) | Workflow-Engine | 3 | backlog | 0/0 |
| [B06](tickets/B06-zustand-locking/README.md) | Zustand & Locking | 3, 5 | backlog | 0/0 |
| [B07](tickets/B07-agent-runtime/README.md) | Agent-Runtime | 2 | backlog | 0/0 |
| [B08](tickets/B08-modell-routing/README.md) | Modell-Routing & Kosten | 3 | backlog | 0/0 |
| [B09](tickets/B09-skills/README.md) | Skills & Agent-Definitionen | 1 | backlog | 0/0 |
| [B10](tickets/B10-arbeitsumgebung/README.md) | Arbeitsumgebung | 2, 4 | backlog | 0/0 |
| [B11](tickets/B11-code-host/README.md) | Code-Host-Anbindung | 4 | backlog | 0/0 |
| [B12](tickets/B12-metriken/README.md) | Beobachtung & Metriken | 2, 6 | backlog | 0/0 |
| [B13](tickets/B13-lernschleifen/README.md) | Lernschleifen | 6 | backlog | 0/0 |

## Aktive Tickets

| Ticket | Titel | Status | Schwierigkeit | Modus | Modell | Owner |
|---|---|---|---|---|---|---|
| [B01-01](tickets/B01-fundament/B01-01-grundgeruest.md) | Grundgerüst: Architektur, Ticket-System und Regeln anlegen | done | 5 | pair | opus | agent:opus |
| [B01-02](tickets/B01-fundament/B01-02-github-umstellung.md) | Doku von GitLab auf GitHub umstellen | done | 2 | agent | haiku | agent:haiku |
| [B01-03](tickets/B01-fundament/B01-03-subagents.md) | Subagents für Umsetzung und Review anlegen | done | 2 | pair | opus | jakob |
| [B01-04](tickets/B01-fundament/B01-04-sperren.md) | Git- und GitHub-Befehle für Agents sperren | in-progress | 3 | pair | opus | jakob |
| [B01-05](tickets/B01-fundament/B01-05-playground-repo.md) | Playground-Repo mit Coupon-Kern anlegen | blocked | 2 | agent | haiku | |

Nächster Schritt: B01-04 im Pair umsetzen. Parallel legt Jakob das leere Repo `agent-factory-playground` für B01-05 an.

## Entscheidungen

| ADR | Titel | Status |
|---|---|---|
| [0001](docs/adr/0001-tickets-als-markdown.md) | Tickets als Markdown-Dateien im Repo | angenommen |
| [0002](docs/adr/0002-github-als-code-host.md) | GitHub als Code-Host | angenommen |
