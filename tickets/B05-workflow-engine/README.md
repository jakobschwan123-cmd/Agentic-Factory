---
id: B05
title: Workflow-Engine
type: epic
status: backlog
etappe: "3"
---

# B05 · Workflow-Engine

Führt Workflows als feste Folge von Steps aus, mit Schleifen, Limits, Abbruch und Eskalation an den Menschen.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B05](../../docs/ARCHITEKTUR.md#b05-workflow-engine)
- **Verträge:** `Step`, `RunContext`, `Workflow`, `WorkflowResult` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B02, B07, B08, B10; für PRs B11

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `Step`-Schnittstelle und Runner mit Logging · Schwierigkeit 3 · pair
- Workflow refine: context → refine → prüfen → Sub-Tasks schreiben · 3 · pair
- Workflow implement mit beiden Review-Schleifen und Limits · 4 · selbst
- Abbruchpfade und Ergebnis `needs-human` · 3 · selbst
- Workflow feedback: PR-Kommentar → Commit oder Antwort (Etappe 4) · 3 · pair

## Verständnis-Check

Wenn B05 fertig ist, kann ich ohne Nachschauen erklären:

- Wo entscheidet Code, und wo das Modell?
- Was passiert nach dem dritten gescheiterten Final Review?
- Warum sind strukturierte Ausgaben zwischen Steps wichtig?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
