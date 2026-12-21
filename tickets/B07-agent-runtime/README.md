---
id: B07
title: Agent-Runtime
type: epic
status: backlog
etappe: "2"
---

# B07 · Agent-Runtime

Führt genau eine Agenten-Runde aus und misst sie: Aufgabe, Modell, Tools und Arbeitsverzeichnis rein, geprüftes Ergebnis und Messwerte raus.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B07](../../docs/ARCHITEKTUR.md#b07-agent-runtime)
- **Verträge:** `AgentTask`, `AgentResult`, `AgentRuntime` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B08, B09, B10

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- Spike: Claude Agent SDK ausprobieren, also Modell wählen, Skill laden, strukturierte Ausgabe, Kosten auslesen · Schwierigkeit 3 · pair
- `AgentRuntime`-Port und Claude-Adapter · 3 · selbst
- Erlaubte Tools und Verbote technisch festlegen · 3 · pair
- Turn- und Budget-Limits · 2 · agent

## Verständnis-Check

Wenn B07 fertig ist, kann ich ohne Nachschauen erklären:

- Was passiert in einer Runde zwischen Modell und Tools?
- Was ist ein Turn, und wovon hängen seine Kosten ab?
- Warum werden Verbote technisch durchgesetzt und nicht nur im Prompt?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
