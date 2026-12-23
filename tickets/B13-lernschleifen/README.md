---
id: B13
title: Lernschleifen
type: epic
status: backlog
etappe: "6"
---

# B13 · Lernschleifen

Macht aus Läufen Verbesserungsvorschläge, ohne die Factory zur Laufzeit zu verstellen: Loop A pro Lauf, Loop B regelmäßig über viele Läufe.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B13](../../docs/ARCHITEKTUR.md#b13-lernschleifen)
- **Verträge:** nutzt `RunRecord` und `TicketSource` aus [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B12, B02

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- Loop A: Learnings-Abschnitt am Ende jedes Laufs, im PR · Schwierigkeit 2 · pair
- Loop B: regelmäßige Auswertung mit Lärmbudget, höchstens 3 Tickets · 4 · pair
- „Kein Self-Tuning“ absichern: Skills und Konfiguration nur per PR änderbar · 2 · selbst

## Verständnis-Check

Wenn B13 fertig ist, kann ich ohne Nachschauen erklären:

- Warum verbessert sich die Factory nicht selbst zur Laufzeit?
- Was ist ein Lärmbudget, und warum ist „nichts gefunden“ normal?
- Wie wird aus einem Learning ein Ticket?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
