---
id: B02
title: Ticket-Modell & Quellen
type: epic
status: backlog
etappe: "1-2"
---

# B02 · Ticket-Modell & Quellen

Ein einheitliches Ticket-Modell für den Kern. Adapter lesen Tickets aus einer Quelle und schreiben Änderungen zurück, zuerst aus Markdown, später aus Jira oder GitHub Issues.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B02](../../docs/ARCHITEKTUR.md#b02-ticket-modell--quellen)
- **Verträge:** `Ticket`, `TicketStatus`, `SubtaskDraft`, `TicketSource` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B01 (Ticket-Format)

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `Ticket` und `TicketSource` in TypeScript festlegen · Schwierigkeit 3 · selbst
- Markdown-Adapter: Frontmatter lesen und schreiben · 3 · pair
- Sub-Tasks als neue Ticket-Dateien anlegen · 2 · agent
- Tests mit Beispiel-Tickets · 2 · agent
- Spike: Was bräuchte ein Jira- oder GitHub-Issue-Adapter? · 3 · pair · später

## Verständnis-Check

Wenn B02 fertig ist, kann ich ohne Nachschauen erklären:

- Was gehört ins Kernmodell, und was bleibt im Adapter?
- Was passiert, wenn ich eine Ticket-Datei ändere, während die Factory sie schreibt?
- Wie würde ein Jira-Adapter dieselbe Schnittstelle erfüllen?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
