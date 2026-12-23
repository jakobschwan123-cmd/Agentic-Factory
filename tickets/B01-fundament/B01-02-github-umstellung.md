---
id: B01-02
title: Doku von GitLab auf GitHub umstellen
type: chore
status: done
difficulty: 2
mode: agent
model: haiku
depends_on: [B01-01]
owner: agent:haiku
pr: "https://github.com/jakobschwan123-cmd/Agentic-Factory/pull/1"
---

# B01-02 · Doku von GitLab auf GitHub umstellen

## Ziel

Die Doku passt zu meiner Plattform: Das Repo liegt auf GitHub. Wo es um meinen Code-Host geht, heißt es also Pull Request statt Merge Request und GitHub statt GitLab.

## Kontext

Die Doku entstand, als das Repo noch auf GitLab geplant war. Bis dieses Ticket erledigt ist, steht in `AGENTS.md` ein Übergangshinweis. Betroffen sind `README.md`, `AGENTS.md`, `BOARD.md`, `docs/` und `tickets/`. Offene Entscheidung 9 in `docs/ARCHITEKTUR.md`.

## Akzeptanzkriterien

- [x] ADR-0002 „GitHub als Code-Host“ in `docs/adr/` angelegt
- [x] In allen Texten „MR“ durch „PR“ (Pull Request) ersetzt; das Ticket-Feld `mr` heißt `pr`, in der Vorlage, in `docs/TICKETS.md` und in allen Tickets
- [x] In `docs/SCHNITTSTELLEN.md` umbenannt: `openMergeRequest` → `openPullRequest`, `MergeRequestRef` → `PullRequestRef`, `MrComment` → `PrComment`, `mrId` → `prId`, Event-Typ `mr.commented` → `pr.commented`, Quelle `gitlab` → `github`
- [x] GitLab-Optionen in B03, B10 und B11 nur dort umbenannt, wo es eindeutig ist, zum Beispiel GitLab-Runner → GitHub-Actions-Runner; die inhaltliche Neubewertung bleibt bei den Spikes in B03 und B11
- [x] Übergangshinweis in `AGENTS.md` entfernt
- [x] Alle Links funktionieren, das Mermaid-Diagramm wird weiter angezeigt

## Log

- 2026-12-21 · angelegt. Gutes erstes Ticket, um den Ablauf Orchestrator → Subagent → PR → Review einmal komplett durchzuspielen.
- 2026-12-23 · umgesetzt und geprüft, wartet auf Review durch Jakob. Umsetzung: Haiku 5.5 als Subagent. Plan, Auftrag, Review und Abschluss: Opus 5.6 als Orchestrator. Eine Nacharbeit: Entscheidung 9 und ADR-0002 sagen jetzt klar, dass die Optionen in B10 und B11 nur umbenannt und noch nicht neu bewertet sind; Ursache war eine ungenaue Vorgabe im Auftrag. Keine Eskalation. Zusätzlich sieben Abschnitts-Links an die Anker-Regel von GitHub angepasst.
- 2026-12-23 · von Jakob gemergt, Status auf done
