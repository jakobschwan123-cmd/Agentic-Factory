---
id: B08
title: Modell-Routing & Kosten
type: epic
status: backlog
etappe: "3"
---

# B08 · Modell-Routing & Kosten

Wählt für jeden Step Modell, Effort und Budget, abhängig von Step-Art, Schwierigkeit und Versuch.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B08](../../docs/ARCHITEKTUR.md#b08-modell-routing--kosten)
- **Verträge:** `ModelChoice`, `ChooseModel` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B12, für die Auswertung

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `config/models.yaml` mit der Grundtabelle · Schwierigkeit 1 · agent
- `chooseModel(step, difficulty, attempt)` mit Tests · 2 · selbst
- Eskalationsregel und Budget pro Lauf · 2 · pair
- Auswertung: Kosten und Erfolgsquote je Modell und Schwierigkeit, braucht B12 · 3 · pair

## Verständnis-Check

Wenn B08 fertig ist, kann ich ohne Nachschauen erklären:

- Wann lohnt sich Opus wirklich?
- Wie würde ich mit Daten zeigen, dass Haiku für Schwierigkeit 2 reicht?
- Was kostet eine Eskalation, und wann ist sie es wert?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
