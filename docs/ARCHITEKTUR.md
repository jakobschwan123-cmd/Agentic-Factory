# Architektur der Agent Factory

Stand: 23.12.2026 · Entwurf v0.1 · Jakob Schwan mit Claude

Die Factory besteht aus 13 Bausteinen in fünf Schichten. Tickets und Trigger liefern Arbeit, deterministischer Code entscheidet, Agenten führen aus, GitHub nimmt die Ergebnisse auf, und Metriken machen das Ganze lernfähig. Dieses Dokument ist die Landkarte: Tickets verweisen auf die Abschnitte hier, die Verträge zwischen den Bausteinen stehen in [SCHNITTSTELLEN.md](SCHNITTSTELLEN.md), Entscheidungen landen als ADR in [adr/](adr/).

## 1. Ziel und Leitplanken

**Ziel:** eine eigene AI Factory, die Tickets refined, umsetzt und reviewt. Sie ist so gebaut, dass ich jedes Teil verstehe, erklären und austauschen kann.

**Leitplanken**

1. **Deterministisch, wo möglich.** Code entscheidet, *wann* etwas passiert und *wie oft*. Das Modell entscheidet nur, *wie* eine Aufgabe gelöst wird. Routing, Schleifen, Limits und Locks sind normaler, testbarer Code.
2. **Der Mensch merged.** Die Factory schlägt vor: Sub-Tasks, PRs, Kommentare. Entscheidungen, Approvals und Merges bleiben beim Menschen.
3. **Bausteine vor Orchestrierung.** Jeder Baustein läuft und ist getestet, bevor er mit anderen verdrahtet wird.
4. **Ports und Adapter.** Der Kern kennt nur Schnittstellen. Markdown, Jira, GitHub und Claude sind austauschbare Adapter.
5. **Messbar ab dem ersten Lauf.** Jede Agenten-Runde hinterlässt Modell, Kosten, Turns, Dauer und Ergebnis.
6. **Kein Self-Tuning zur Laufzeit.** Die Factory verbessert sich nur über reviewbare Diffs oder Tickets.
7. **Verständnis vor Tempo.** Kernstücke baue ich selbst. Delegiert wird nur, was ich danach erklären kann.

**Nicht-Ziele für v1:** keine Oberfläche, kein automatisches Mergen, kein Betrieb für andere Teams, keine echten Kunden- oder Personendaten.

## 2. Zwei Ebenen

Dieselben Ideen tauchen auf zwei Ebenen auf:

| | Ebene 1: wie ich die Factory baue | Ebene 2: die Factory selbst |
|---|---|---|
| Was | Claude Code in diesem Repo | Software, die Tickets eigenständig bearbeitet |
| Tickets | Markdown in `tickets/` | zuerst dasselbe Markdown-Format, später Jira oder GitHub Issues |
| Orchestrator | Opus 5.5 in der Claude-Code-Session | Workflow-Engine (B05), deterministischer Code |
| Modellwahl | Modell beim Aufruf des Subagents, nach Schwierigkeit | Modell-Routing (B08) |
| Auslöser | ich, im Chat | Trigger (B03) |

Ebene 1 ist der Prototyp von Ebene 2. Je weiter die Factory wächst, desto mehr Arbeit aus Ebene 1 übernimmt sie. Am Ende bearbeitet sie ihre eigenen Tickets.

## 3. Überblick

```mermaid
flowchart TB
    human([Mensch])

    subgraph eingang[Eingang]
        B02[B02 Tickets]
        B03[B03 Trigger und Events]
    end

    subgraph steuerung[Steuerung, deterministisch]
        B04[B04 Dispatcher]
        B05[B05 Workflow-Engine]
        B06[(B06 Zustand und Locks)]
    end

    subgraph ausfuehrung[Ausführung, KI]
        B07[B07 Agent-Runtime]
        B08[B08 Modell-Routing]
        B09[B09 Skills]
        B10[B10 Arbeitsumgebung]
    end

    subgraph ausgang[Ausgang]
        B11[B11 Code-Host GitHub]
    end

    subgraph lernen[Lernen]
        B12[B12 Beobachtung]
        B13[B13 Lernschleifen]
    end

    human -->|Status ändern, kommentieren| B02
    B02 --> B03
    B03 -->|FactoryEvent| B04
    B04 -->|Decision| B05
    B04 -.-> B06
    B05 -.-> B06
    B05 -->|AgentTask| B07
    B08 --> B07
    B09 --> B07
    B10 --> B07
    B07 -->|AgentResult| B05
    B05 -->|Sub-Tasks, Status| B02
    B05 -->|Branch, PR| B11
    B11 -->|PR zum Review| human
    B05 -->|RunRecord| B12
    B12 --> B13
    B13 -->|höchstens 3 Tickets| B02
```

B01 liegt unter allem: Repo, Ticket-System und Regeln für Menschen und Agents.

| Baustein | Aufgabe in einem Satz | Etappe |
|---|---|---|
| B01 Fundament & Projektsteuerung | Repo, Ticket-System und Regeln für Menschen und Agents | 0 |
| B02 Ticket-Modell & Quellen | Einheitliches Ticket-Modell, Adapter für Markdown, später Jira oder GitHub Issues | 1–2 |
| B03 Trigger & Events | Macht aus „etwas ist passiert“ ein einheitliches Event | 2, 5 |
| B04 Dispatcher | Entscheidet ohne KI, welcher Workflow läuft, oder keiner | 3 |
| B05 Workflow-Engine | Führt Workflows als feste Folge von Steps aus, mit Schleifen und Limits | 3 |
| B06 Zustand & Locking | Weiß, wo ein Ticket steht, und verhindert doppelte Läufe | 3, 5 |
| B07 Agent-Runtime | Führt genau eine Agenten-Runde aus und misst sie | 2 |
| B08 Modell-Routing & Kosten | Wählt Modell, Effort und Budget je Step und Schwierigkeit | 3 |
| B09 Skills & Agent-Definitionen | Das Fachwissen: wie refine, implement, review und feedback ablaufen | 1 |
| B10 Arbeitsumgebung | Isolierter Arbeitsplatz für den Agenten | 2, 4 |
| B11 Code-Host-Anbindung | Branches, PRs und Kommentare in GitHub | 4 |
| B12 Beobachtung & Metriken | Zeichnet jede Runde auf: Kosten, Turns, Ergebnis | 2, 6 |
| B13 Lernschleifen | Macht aus vielen Läufen Verbesserungsvorschläge | 6 |

## 4. Der Weg eines Tickets

Beispiel: das Ticket `PG-01` „Coupons bekommen einen Mindestbestellwert“. Es liegt im Playground-Repo, im selben Format wie unsere eigenen Tickets.

1. **Ich** setze `PG-01` auf `status: refine`.
2. **B03 Trigger** bemerkt die Änderung und erzeugt ein `FactoryEvent` vom Typ `ticket.status_changed` mit Auslöser `jakob`.
3. **B04 Dispatcher** prüft: Der Auslöser ist nicht die Factory selbst, es läuft kein anderer Lauf, und `refine` gehört zum Workflow refine. Entscheidung: `run refine PG-01`.
4. **B05 Workflow-Engine** holt einen Lock (B06) und führt die Steps aus:
   - `context`: Haiku sucht die relevanten Dateien im Ziel-Repo.
   - `refine`: Opus zerlegt das Ticket mit dem refine-Skill (B09) in Sub-Tasks, als strukturierte JSON-Antwort.
   - Code prüft die Antwort gegen das Schema und schreibt die Sub-Tasks ins Ticket-System (B02). Status `ready`.
5. **B12** speichert für jede Agenten-Runde einen `RunRecord`.
6. **Ich** prüfe die Sub-Tasks und gebe frei: `status: in-progress`, `owner: factory`. Der Workflow implement startet:
   - Arbeitsplatz anlegen (B10), Modell je Sub-Task nach Schwierigkeit wählen (B08).
   - Je Sub-Task Implement ⇄ Review, bis es passt (höchstens 2 Durchläufe).
   - Für den ganzen PR Final Review ⇄ Fixup (höchstens 3 Durchläufe), dann Cleanup der Commit-History.
   - **B11** pusht den Branch und öffnet einen PR. Status `review`.
7. **Ich** reviewe den PR und kommentiere. Der Workflow feedback arbeitet Kommentare als Commit ein oder beantwortet Fragen.
8. **Ich** merge. Status `done`. **B13** hält Learnings fest (Loop A) und wertet regelmäßig viele Läufe aus (Loop B).

Jeder Step startet durch eine Aktion von mir. Ob später einzelne Übergänge automatisch laufen dürfen, ist eine offene Entscheidung (Abschnitt 7).

## 5. Die Bausteine

Für jeden Baustein: Aufgabe, Abgrenzung, Optionen mit Empfehlung für den Start, Lernziele. Die Optionen sind der Platz für meine eigene Handschrift. Jede Wahl wird als ADR festgehalten.

### B01 Fundament & Projektsteuerung

**Aufgabe:** das Repo als gemeinsamer Arbeitsplatz für mich, andere Menschen und Agents. Zugleich Ebene 1 der Factory: Opus 5.5 orchestriert in Claude Code, Subagents setzen nach Schwierigkeit um.

**Bestandteile:** `BOARD.md` (Stand), `tickets/` (eine Datei pro Ticket), `AGENTS.md` und `CLAUDE.md` (Regeln), `docs/TICKETS.md` (Format, Schwierigkeit, Modelle, Lernmodus), `docs/adr/` (Entscheidungen), `.claude/agents/` (Subagents `implementer` und `reviewer`), später `.claude/skills/`.

| Option für die Ticket-Ablage | Stärken | Schwächen |
|---|---|---|
| Eine Markdown-Datei mit allen Tickets | maximal einfach | Merge-Konflikte bei parallelen Agents, keine Historie pro Ticket |
| **Index plus eine Datei pro Ticket** (vorgeschlagen, ADR-0001) | parallel bearbeitbar, maschinenlesbar, Historie pro Ticket | Index muss gepflegt werden, später per Skript |
| GitHub Issues | Labels, Boards, Webhooks | außerhalb des Repos, für Agents umständlicher |
| Jira | Unternehmensstandard | Setup und Service-User nötig |

**Handschrift:** Das Ticket-Format ist zugleich das erste Eingabeformat der Factory (B02). Wer es gut entwirft, spart sich später einen Adapter.

**Lernziele:** Wie Claude Code `CLAUDE.md`, Skills und Subagents lädt. Wie Modellwahl über Subagents funktioniert. Warum klare Regeln für Agents mehr bringen als gute Einzel-Prompts.

### B02 Ticket-Modell & Quellen

**Aufgabe:** ein einheitliches Ticket-Modell für den Kern, plus Adapter, die Tickets aus einer Quelle lesen und Änderungen zurückschreiben.

**Abgrenzung:** liest, ändert Status, kommentiert, legt Sub-Tasks an. Entscheidet nicht, was passiert; das macht B04.

| Option | Stärken | Schwächen |
|---|---|---|
| **Markdown im Repo** (Start) | kein Setup, versioniert, dasselbe Format wie unsere Tickets | keine Benachrichtigungen, Statuswechsel nur per Commit |
| GitHub Issues | nah am Code, Labels, Webhooks | API-Zugriff und Token nötig |
| Jira | dort, wo Fachbereiche arbeiten | Service-User, Feld-Mapping, Automation-Regeln |

**Empfehlung:** Markdown zuerst. Den Port so schneiden, dass Jira später nur ein weiterer Adapter ist.

**Lernziele:** Ports und Adapter. Wie man ein fremdes Datenmodell auf das eigene abbildet. Was passiert, wenn zwei gleichzeitig dasselbe Ticket ändern.

### B03 Trigger & Events

**Aufgabe:** Alles, was Arbeit auslösen kann, wird zu einem einheitlichen `FactoryEvent`. Danach ist egal, woher es kam.

**Abgrenzung:** erkennt und normalisiert. Ob etwas passiert, entscheidet B04.

Hier gibt es am meisten Spielraum für eigene Wege:

| Option | So funktioniert es | Stärken | Schwächen |
|---|---|---|---|
| **A · Manuell (CLI)** | `factory run refine PG-01` | einfach, ideal zum Lernen und Debuggen | nicht autonom |
| **B · Polling** | ein Scheduler sucht alle paar Minuten Tickets mit passendem Status | keine Webhooks, robust, leicht wiederholbar | Verzögerung, unnötige Abfragen |
| C · GitLab-CI per Trigger-API | Webhook oder Jira-Automation startet eine CI-Pipeline mit Payload | keine eigene Infrastruktur | Container-Build pro Event, langsam, Locking pro Ticket schwierig |
| D · Webhook-Dienst mit Queue | ein kleiner Dienst prüft die Signatur und legt Jobs in eine Queue, Worker arbeiten sie ab | schnell, Zustand und Locks pro Ticket möglich | eigener Dienst muss betrieben werden |
| E · GitLab-eigene Agent-Flows | GitLab führt Agenten-Flows in CI aus | tief integriert | weniger Kontrolle, Bindung an die Plattform |

**Empfehlung:** A in Etappe 2 bis 4, dann B oder D in Etappe 5. B wird oft übersehen und ist elegant: Die Factory ist dann ein Arbeiter, der eine Warteschlange abarbeitet, nämlich alle Tickets mit einem bestimmten Status.

**Pflicht bei jeder Variante:** Jedes Event hat eine eindeutige ID (Idempotenz) und einen Auslöser (`actor`), damit die Factory ihre eigenen Änderungen erkennt. Webhooks prüfen ein Secret.

**Lernziele:** Push gegen Pull. Idempotenz. Warum Loop-Prevention nötig ist.

### B04 Dispatcher

**Aufgabe:** aus Event und aktuellem Ticket-Zustand genau eine Entscheidung machen: Workflow X starten oder überspringen. Kein Agent, sondern eine reine Funktion.

**Regeln für den Start**

- Loop-Prevention: Events, die die Factory selbst ausgelöst hat, werden übersprungen.
- Zuordnung: `refine` → Workflow refine; `in-progress` mit `owner: factory` → Workflow implement; Kommentar auf einem Factory-PR → Workflow feedback.
- Läuft für das Ticket schon ein Lauf (Lock), wird übersprungen.
- Fail closed: Ist etwas unklar, wird übersprungen, immer mit Begründung.

**Optionen:** Regeln als Code (Empfehlung). Regeln als Konfigurationsdatei: flexibler, aber schwerer zu testen. LLM als Klassifizierer: nicht empfohlen, weil nicht deterministisch und nicht reproduzierbar.

**Lernziele:** reine Funktionen, tabellengetriebene Tests, warum „fail closed“ die sichere Voreinstellung ist.

### B05 Workflow-Engine

**Aufgabe:** führt einen Workflow als feste Folge von Steps aus, mit Schleifen, Limits, Abbruch und Eskalation an den Menschen (`needs-human`).

| Workflow | Steps |
|---|---|
| refine | context → refine → Antwort prüfen → Sub-Tasks schreiben |
| implement | je Sub-Task Implement ⇄ Review (max. 2) → Final Review ⇄ Fixup (max. 3) → Cleanup → PR |
| feedback | Kommentar lesen → Änderung committen oder Frage beantworten |
| capture-learnings | nach einem Lauf festhalten, was die Arbeit erschwert hat (Etappe 6) |

| Option | Stärken | Schwächen |
|---|---|---|
| **Workflows als TypeScript-Funktionen** (Start) | einfach, debugbar | wird bei vielen Workflows unübersichtlich |
| Zustandsmaschine (z. B. XState) | Zustände und Übergänge explizit und visualisierbar | Lernkurve |
| Deklarativ (YAML) | Workflows ohne Code änderbar | Logik versteckt, schwer zu debuggen |
| LLM-Orchestrator | Opus entscheidet den nächsten Step selbst | flexibel, aber schwer zu kontrollieren und zu messen |

**Handschrift:** Hier entscheidet sich, wie viel Freiheit die Agenten bekommen. Ein guter Mittelweg: fester Rahmen in Code, innerhalb eines Steps plant das Modell frei. Limits und erlaubte Steps sind Konfiguration. So lässt sich die Freiheit später schrittweise erhöhen, wenn die Modelle besser werden.

**Lernziele:** Schleifen mit Abbruchkriterien. Strukturierte Ausgaben als Vertrag zwischen Steps. Fehler- und Eskalationspfade.

### B06 Zustand & Locking

**Aufgabe:** wissen, wo jedes Ticket steht (Status, laufender Lauf, Versuche je Step), und verhindern, dass zwei Läufe dasselbe Ticket bearbeiten.

**Warum ein eigener Baustein:** Läuft die Factory in CI-Pipelines, lassen sich Läufe oft nur grob serialisieren, nicht sauber pro Ticket. Deshalb braucht es einen eigenen Lock pro Ticket und PR.

| Option | Stärken | Schwächen |
|---|---|---|
| **Zustand im Ticket plus Lockdatei** (lokal) | nichts zu betreiben | funktioniert nur auf einem Rechner |
| SQLite | einfach und atomar | nur ein Host |
| Postgres oder Redis | mehrere Worker, echte Locks | muss betrieben werden |
| GitHub-Labels als Lock | kein eigener Speicher | nicht atomar, Race Conditions |

**Empfehlung:** Zustand im Ticket plus Lockdatei bis Etappe 4, ab dem Dienst in Etappe 5 eine Datenbank. Locks haben immer eine Ablaufzeit (TTL), damit abgestürzte Läufe nicht ewig blockieren.

**Lernziele:** Race Conditions, atomare Operationen, TTL und Idempotenz.

### B07 Agent-Runtime

**Aufgabe:** führt genau eine Agenten-Runde aus. Aufgabe, Modell, Tools und Arbeitsverzeichnis gehen rein, ein geprüftes Ergebnis und Messwerte kommen raus. Die Runtime orchestriert nichts.

| Option | Stärken | Schwächen |
|---|---|---|
| **Claude Agent SDK in TypeScript** (Empfehlung) | dasselbe Fundament wie Claude Code: Tools, Skills, Subagents, strukturierte Ausgaben | an Claude gebunden, deshalb der Port |
| Claude Code headless (`claude -p`) | in Minuten ausprobiert | weniger Kontrolle, Ausgabe muss geparst werden |
| Direkt die Messages-API | volle Kontrolle | Tool-Schleife selbst bauen |

**Sicherheit:** Erlaubte Tools werden explizit freigegeben. Gefährliches wie Merge, Approve, Force-Push oder Löschen wird technisch verboten, nicht nur im Prompt.

**Erster Schritt:** ein Spike, der die SDK-Details prüft (Modell wählen, Skill laden, strukturierte Ausgabe, Kosten auslesen), bevor der Port festgezurrt wird.

**Lernziele:** Was zwischen Modell und Tools passiert. Was ein Turn ist. Warum strukturierte Ausgaben.

### B08 Modell-Routing & Kosten

**Aufgabe:** wählt für jeden Step Modell, Effort und Budget, abhängig von Step-Art, Schwierigkeit und Versuch.

| Step | Modell für den Start |
|---|---|
| context, triage | Haiku 5.5 |
| refine | Opus 5.5 |
| implement | Sonnet 5.5; bei Schwierigkeit 1–2 Haiku 5.5 |
| review je Sub-Task | Sonnet 5.5 |
| final review | Opus 5.5 |
| fixup, cleanup | Sonnet 5.5 |
| feedback | Opus 5.5 |

**Regeln:** Scheitert ein Step zweimal im Review, wird eine Modellstufe höher eskaliert. Jeder Lauf hat ein Budget; wird es überschritten, endet er mit `needs-human`. Hoher Effort nur dort, wo Nachdenken sich lohnt, also bei refine und final review.

**Optionen:** statisch pro Step, nach Schwierigkeit, Eskalationsleiter oder Kaskade (erst günstig, das Review entscheidet über einen neuen Versuch mit größerem Modell). **Empfehlung:** statische Tabelle, Schwierigkeit als Override, dazu Eskalation. Alles steht in `config/models.yaml`.

**Verbindung zu Ebene 1:** Dieselbe Schwierigkeitsskala gilt für meine eigenen Tickets ([TICKETS.md](TICKETS.md)). So sammle ich Erfahrung damit, bevor die Factory sie nutzt.

**Lernziele:** die Abwägung zwischen Kosten und Qualität. Wie man Routing mit Daten aus B12 begründet statt mit Bauchgefühl.

### B09 Skills & Agent-Definitionen

**Aufgabe:** das Fachwissen der Factory, also wie refine, implement, review und feedback ablaufen. Jeder Skill ist eine `SKILL.md` mit klarer Ein- und Ausgabe.

**Trennung:** Der Skill sagt, *wie* eine Aufgabe gelöst wird. Der Workflow (B05) sagt, *wann* und *wie oft*.

**Jeder Skill beschreibt:** Zweck, Eingaben, Arbeitsschritte, Ausgabeformat (JSON-Schema) und Grenzen, also was der Skill nicht tun darf.

| Option für die Ablage | Wann |
|---|---|
| **Im Factory-Repo unter `.claude/skills/`** | zum Start |
| Eigenes Plugin- oder Marketplace-Repo | sobald mehrere Repos die Skills nutzen |
| Domain-Skills im Ziel-Repo | Wissen, das nur ein Projekt betrifft |

**Qualität:** Golden Tickets, also Beispieltickets mit erwarteter Zerlegung, testen die Skills. Die Skill-Version steht in jedem `RunRecord`, damit Verbesserungen messbar sind.

**Lernziele:** Prompt als Vertrag. Warum ein Skill einzeln funktionieren muss, bevor er orchestriert wird. Wie man Skills testet.

### B10 Arbeitsumgebung

**Aufgabe:** gibt dem Agenten einen isolierten Arbeitsplatz mit Checkout, Abhängigkeiten und begrenzten Rechten und räumt danach auf.

| Option | Stärken | Schwächen |
|---|---|---|
| **git worktree lokal** (Etappe 2–3) | sofort da, schnell | keine echte Isolation |
| DevContainer oder Docker (Etappe 4) | reproduzierbar; im Container darf der Agent mehr | Setup, Build-Zeit |
| CI-Job auf einem GitHub-Actions-Runner | läuft ohne Laptop | Build pro Lauf, Runner nötig |
| VM pro Ticket | langlebig, interaktiv möglich | teuer, muss betrieben werden |

**Secrets:** nur das Nötigste, nie im Repo, Tokens mit minimalen Rechten und ohne Merge-Recht.

**Lernziele:** Isolation, Reproduzierbarkeit, Least Privilege.

### B11 Code-Host-Anbindung

**Aufgabe:** bringt Ergebnisse dorthin, wo Menschen reviewen: Branch, Commit, PR, Kommentar. PR-Kommentare werden als Feedback zurückgelesen.

| Option | Stärken | Schwächen |
|---|---|---|
| **Eigener schmaler Adapter über die GitHub-API** (Empfehlung) | wenige, klar definierte Operationen | etwas eigener Code |
| `gh` CLI im Agenten mit Allowlist | schnell eingerichtet | der Agent hat mehr Spielraum |
| GitHub-MCP für den Agenten | sehr flexibel | am wenigsten kontrollierbar |

**Regeln:** Der Adapter kann bewusst nicht mergen und nicht approven. Die Factory hat eine erkennbare Identität, etwa einen eigenen Token oder eine Kennzeichnung, damit B04 ihre eigenen Kommentare erkennt.

**Lernziele:** API-Adapter gegen Agenten-Tool. Wie Identität Schleifen verhindert.

### B12 Beobachtung & Metriken

**Aufgabe:** Jede Agenten-Runde hinterlässt einen `RunRecord`, und die Konversation wird als Transkript aufbewahrt.

**Ablage nach Lebensdauer:** Transkript (Tage, volles Detail), Lauf-Artefakt (Wochen, Evidenz), Metriken (Monate, nur Zahlen).

**Start:** `runs/metrics.jsonl` mit einer Zeile pro Runde, Transkripte unter `runs/<runId>/`. Transkripte kommen nicht ins Git, weil sie beliebige Inhalte enthalten können.

**Harte Metriken:** Kosten, Turns, Dauer, Erfolg, Review-Schleifen, Eskalationen. **Weiche Metriken:** Änderungswünsche bis zum Merge, Anteil der PRs ohne Nacharbeit, meine eigene Bewertung der PR-Qualität.

**Lernziele:** welche Zahlen Routing und Skills wirklich verbessern.

### B13 Lernschleifen

**Aufgabe:** aus Läufen lernen, ohne die Factory zur Laufzeit zu verstellen.

- **Loop A, pro Lauf:** Am Ende notiert der Agent, was die Arbeit erschwert hat, zum Beispiel fehlender Kontext, eine unklare Anforderung oder Werkzeugprobleme. Das landet im PR, den ich ohnehin lese.
- **Loop B, regelmäßig:** sammeln → triage (Haiku) → analysieren (Opus) → höchstens 3 Tickets oder 1 PR. „Nichts gefunden“ ist der Normalfall (Lärmbudget).

**Regel:** Skills, Routing und Workflows ändern sich nur per Ticket oder PR.

**Lernziele:** Feedback-Schleifen, Lärmbudget, warum kein Self-Tuning.

## 6. Etappen

Jede Etappe endet mit etwas, das läuft.

| Etappe | Fertig, wenn … | Bausteine |
|---|---|---|
| 0 · Fundament | Repo, Ticket-System und Regeln stehen; Opus orchestriert erste Tickets mit Subagents | B01 |
| 1 · Erster Skill | Der refine-Skill zerlegt ein Markdown-Ticket in Claude Code sauber in Sub-Tasks | B09, B02 (Format) |
| 2 · Ohne Chat | `factory run refine PG-01` läuft als Skript, schreibt Sub-Tasks ins Ticket und loggt einen RunRecord | B07, B02, B10 (Worktree), B12 |
| 3 · Gesteuert | Dispatcher und Workflow-Engine laufen; implement mit Review-Schleifen im Playground; Modell nach Schwierigkeit | B04, B05, B06, B08 |
| 4 · GitHub | Die Factory öffnet PRs im Playground-Repo und arbeitet PR-Kommentare ein | B11, B10 (Container) |
| 5 · Ohne Laptop | Ein Statuswechsel startet die Factory, ohne dass ich etwas tue; Locks verhindern Doppel-Läufe | B03, B06, B10 |
| 6 · Lernen | Metriken werden ausgewertet, Loop A und Loop B laufen | B12, B13 |
| 7 · Optional | Jira-Adapter, kleine Oberfläche, die Factory bearbeitet ihre eigenen Tickets | B02 und weitere |

**Playground:** Ab Etappe 1 arbeitet die Factory an einem eigenen kleinen Repo, `agent-factory-playground`: eine Coupon-Logik in TypeScript mit Tests, ohne echte Daten. So bleibt das Factory-Repo sauber, und Fehler kosten nichts.

## 7. Offene Entscheidungen

Jede Entscheidung wird ein ADR, sobald sie getroffen ist.

| # | Frage | Wann |
|---|---|---|
| 1 | Ticket-Ablage: Index plus Dateien oder eine einzige Datei? Vorschlag in ADR-0001 | jetzt |
| 2 | Playground-Repo: Umfang und Fachlichkeit | Etappe 1 |
| 3 | API-Zugang und Kostenrahmen klären: eigener API-Key, Budget | vor Etappe 2 |
| 4 | Wie viel Autonomie: jeder Step durch mich ausgelöst oder automatische Ketten bei geringer Schwierigkeit? | Etappe 3 |
| 5 | Workflow-Engine: TypeScript-Funktionen oder Zustandsmaschine? | Etappe 3 |
| 6 | Modell-Routing: Tabelle mit Eskalation oder Kaskade? | Etappe 3 |
| 7 | Skills im Factory-Repo lassen oder eigenes Plugin-Repo? | Etappe 4 |
| 8 | Trigger für Etappe 5: Polling oder Webhook-Dienst, und wo läuft er? | Etappe 5 |
| 9 | Code-Host: GitHub ist entschieden, siehe [ADR-0002](adr/0002-github-als-code-host.md). Die Optionen in B03, B10 und B11 wurden für GitLab bewertet und müssen für GitHub neu bewertet werden, etwa GitHub Actions, `gh` und die GitHub-API; in B10 und B11 sind bisher nur die Namen angepasst | vor Etappe 4 |

## 8. Begriffe

| Begriff | Bedeutung hier |
|---|---|
| Factory | Software, die Tickets ohne Chat-Begleitung refined, umsetzt und reviewt |
| Ticket, Sub-Task | Arbeitseinheit mit Ziel und Akzeptanzkriterien; ein Sub-Task ist Teil eines Tickets |
| Event | normalisierte Meldung „etwas ist passiert“ (B03) |
| Dispatcher | entscheidet ohne KI, ob und welcher Workflow läuft (B04) |
| Workflow | feste Folge von Steps für eine Aufgabe, z. B. implement (B05) |
| Step | ein Schritt im Workflow; ein Agenten-Step erzeugt eine Runde |
| Runde | ein Aufruf der Agent-Runtime; besteht aus mehreren Turns |
| Turn | eine Antwort des Modells, gegebenenfalls mit Tool-Aufrufen |
| Skill | Anleitung als `SKILL.md`: wie eine Aufgabe gelöst wird (B09) |
| Subagent | eigener Agent mit eigenem Modell und Auftrag, von einem Orchestrator aufgerufen |
| Orchestrator | zerlegt und verteilt Arbeit; auf Ebene 1 Opus, auf Ebene 2 die Workflow-Engine |
| Port, Adapter | Schnittstelle im Kern; konkrete Anbindung an ein System |
| Lock | Sperre, damit nur ein Lauf pro Ticket arbeitet (B06) |
| RunRecord | Messdatensatz einer Runde (B12) |
| Eskalation | Wechsel zu einem stärkeren Modell oder zum Menschen |
| Lärmbudget | Obergrenze für Verbesserungsvorschläge pro Auswertung (B13) |
