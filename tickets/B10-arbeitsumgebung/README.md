---
id: B10
title: Arbeitsumgebung
type: epic
status: backlog
etappe: "2, 4"
---

# B10 · Arbeitsumgebung

Gibt dem Agenten einen isolierten Arbeitsplatz mit Checkout, Abhängigkeiten und begrenzten Rechten und räumt danach auf.

- **Architektur:** [ARCHITEKTUR.md, Abschnitt B10](../../docs/ARCHITEKTUR.md#b10-arbeitsumgebung)
- **Verträge:** `Workspace`, `WorkspaceProvider` in [SCHNITTSTELLEN.md](../../docs/SCHNITTSTELLEN.md)
- **Hängt ab von:** nichts

## Tickets

| Ticket | Titel | Status |
|---|---|---|
| – | noch keine | |

## Subtask-Ideen

Noch nicht angelegt. Wir machen gemeinsam Tickets mit Schwierigkeit, Modus und Modell daraus.

- git worktree pro Lauf, inklusive Aufräumen · Schwierigkeit 2 · pair
- Secrets als Umgebungsvariablen, nie im Repo · 2 · selbst
- DevContainer mit Node, Git und SDK (Etappe 4) · 3 · pair
- Spike: GitHub-Actions-Runner für Etappe 5 · 3 · pair

## Verständnis-Check

Wenn B10 fertig ist, kann ich ohne Nachschauen erklären:

- Warum braucht der Agent einen isolierten Arbeitsplatz?
- Was darf der Agent dort, und was nicht?
- Was passiert mit dem Arbeitsplatz, wenn ein Lauf abstürzt?

## Mein Verständnis

_Hier halte ich in eigenen Worten fest, wie der Baustein funktioniert, sobald er steht._
