---
id: B11
title: Code-Host-Anbindung
type: epic
status: backlog
etappe: "4"
---

# B11 · Code-Host-Anbindung

Bringt Ergebnisse dorthin, wo Menschen reviewen: Branch, Commit, MR und Kommentar. MR-Kommentare werden als Feedback zurückgelesen.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B11](../../docs/ARCHITEKTUR.md#b11-code-host-anbindung)
- **Verträge:** `CodeHost`, `MergeRequestRef`, `MrComment` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** B10

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- `CodeHost`-Port und GitLab-Adapter: Branch pushen, MR öffnen · Schwierigkeit 3 · pair
- MR-Kommentare seit einem Zeitpunkt lesen · 2 · agent
- Eigene Kommentare erkennbar machen, über Identität oder Kennzeichnung · 2 · selbst
- Token mit minimalen Rechten einrichten · 1 · selbst

## Verständnis-Check

Wenn B11 fertig ist, kann ich ohne Nachschauen erklären:

- Warum kann der Adapter nicht mergen?
- Wie erkennt die Factory ihre eigenen Kommentare?
- Was unterscheidet einen API-Adapter von einem Tool, das der Agent selbst bedient?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
