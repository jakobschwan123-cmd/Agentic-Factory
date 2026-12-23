---
id: B06
title: Zustand & Locking
type: epic
status: backlog
etappe: "3, 5"
---

# B06 · Zustand & Locking

Weiß, wo jedes Ticket steht, und verhindert, dass zwei Läufe dasselbe Ticket bearbeiten.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B06](../../docs/ARCHITEKTUR.md#b06-zustand--locking)
- **Verträge:** `TicketState`, `LockStore` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B02

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- Zustand im Ticket-Frontmatter: Status, Owner, Versuche · Schwierigkeit 2 · pair
- Lock mit Ablaufzeit, lokal als Lockdatei · 3 · selbst
- Spike: Lock-Store für den Dienst (SQLite, Postgres oder Redis) · 3 · pair · Etappe 5

## Verständnis-Check

Wenn B06 fertig ist, kann ich ohne Nachschauen erklären:

- Was ist eine Race Condition, und wo kann sie hier auftreten?
- Warum braucht ein Lock eine Ablaufzeit?
- Warum reichen GitHub-Labels als Lock nicht aus?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
