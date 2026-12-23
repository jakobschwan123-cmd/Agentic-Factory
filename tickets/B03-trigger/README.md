---
id: B03
title: Trigger & Events
type: epic
status: backlog
etappe: "2, 5"
---

# B03 · Trigger & Events

Macht aus allem, was Arbeit auslösen kann, ein einheitliches `FactoryEvent`. Danach ist egal, woher es kam.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B03](../../docs/ARCHITEKTUR.md#b03-trigger--events)
- **Verträge:** `FactoryEvent` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B02

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `FactoryEvent` und CLI `factory run <workflow> <ticket>` · Schwierigkeit 2 · pair
- Polling: Tickets mit passendem Status finden und Events erzeugen · 3 · selbst
- Idempotenz: verarbeitete Event-IDs merken · 2 · agent
- Spike: Polling, Webhook-Dienst und CI-Trigger für Etappe 5 vergleichen, Ergebnis als ADR · 4 · pair

## Verständnis-Check

Wenn B03 fertig ist, kann ich ohne Nachschauen erklären:

- Push oder Pull: Was spricht wofür?
- Warum braucht jedes Event eine ID und einen Auslöser?
- Was passiert, wenn dasselbe Event zweimal ankommt?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
