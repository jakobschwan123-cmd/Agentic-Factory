---
id: B12
title: Beobachtung & Metriken
type: epic
status: backlog
etappe: "2, 6"
---

# B12 · Beobachtung & Metriken

Jede Agenten-Runde hinterlässt einen `RunRecord`, und die Konversation wird als Transkript aufbewahrt.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B12](../../docs/ARCHITEKTUR.md#b12-beobachtung--metriken)
- **Verträge:** `RunRecord`, `MetricsSink` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B07

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `RunRecord` nach `runs/metrics.jsonl` schreiben · Schwierigkeit 2 · agent
- Transkript pro Lauf ablegen und vom Git ausnehmen · 2 · agent
- Auswerteskript: Kosten und Erfolg je Modell, Step und Schwierigkeit · 3 · selbst
- Später: Dashboard, zum Beispiel in Datadog · 3 · pair

## Verständnis-Check

Wenn B12 fertig ist, kann ich ohne Nachschauen erklären:

- Welche drei Zahlen sagen am meisten über die Factory?
- Warum kommen Transkripte nicht ins Git?
- Wie hilft mir die Auswertung beim Modell-Routing?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
