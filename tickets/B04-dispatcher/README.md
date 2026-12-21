---
id: B04
title: Dispatcher
type: epic
status: backlog
etappe: "3"
---

# B04 · Dispatcher

Entscheidet ohne KI aus Event und Ticket-Zustand, ob und welcher Workflow läuft. Eine reine Funktion, kein Agent.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B04](../../docs/ARCHITEKTUR.md#b04-dispatcher)
- **Verträge:** `FactoryEvent`, `Decision`, `Route`, `TicketState` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B03 (Event-Format), B06 (Zustand)

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- Routing-Regeln als reine Funktion · Schwierigkeit 3 · selbst
- Loop-Prevention: eigene Events erkennen · 2 · selbst
- Fail closed, mit Begründung in jeder Entscheidung · 2 · pair
- Tabellengetriebene Tests für alle Regeln · 2 · agent

## Verständnis-Check

Wenn B04 fertig ist, kann ich ohne Nachschauen erklären:

- Warum ist der Dispatcher kein Agent?
- Was passiert, wenn die Factory ihren eigenen Kommentar als Event bekommt?
- Wie teste ich eine Routing-Regel in unter einer Sekunde?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
