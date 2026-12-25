---
id: B01
title: Fundament & Projektsteuerung
type: epic
status: in-progress
etappe: "0"
---

# B01 · Fundament & Projektsteuerung

Das Repo als gemeinsamer Arbeitsplatz für mich, andere Menschen und Agents: Ticket-System, Regeln, Entscheidungen. Zugleich Ebene 1 der Factory: Opus orchestriert in Claude Code, Subagents setzen nach Schwierigkeit um.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B01](../../docs/ARCHITEKTUR.md#b01-fundament--projektsteuerung)
- **Verträge:** Ticket-Format in [TICKETS.md](../../docs/TICKETS.md)
- **Hängt ab von:** nichts

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| [B01-01](B01-01-grundgeruest.md) | Grundgerüst aus Architektur, Ticket-System und Regeln anlegen | done |
| [B01-02](B01-02-github-umstellung.md) | Doku von GitLab auf GitHub umstellen | done |
| [B01-03](B01-03-subagents.md) | Subagents für Umsetzung und Review anlegen | done |
| [B01-04](B01-04-sperren.md) | Git- und GitHub-Befehle für Agents sperren | in-progress |
| [B01-05](B01-05-playground-repo.md) | Playground-Repo mit Coupon-Kern anlegen | blocked |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- TypeScript-Setup: Node-Version, `tsconfig`, Test-Runner, Linter · Schwierigkeit 1 · agent
- Skript, das `BOARD.md` aus dem Ticket-Frontmatter erzeugt · 2 · agent
- API-Zugang und Kostenrahmen klären: eigener API-Key, Budget · organisatorisch · selbst

## Verständnis-Check

Wenn B01 fertig ist, kann ich ohne Nachschauen erklären:

- Wie lädt Claude Code `CLAUDE.md`, `AGENTS.md`, Skills und Subagents?
- Woran erkennt ein Agent, welches Ticket er nehmen darf, und wie belegt er es?
- Warum eine Datei pro Ticket und nicht eine große Datei?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
