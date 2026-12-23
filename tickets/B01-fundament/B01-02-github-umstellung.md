---
id: B01-02
title: Doku von GitLab auf GitHub umstellen
type: chore
status: in-progress
difficulty: 2
mode: agent
model: haiku
depends_on: [B01-01]
owner: agent:haiku
mr: "https://github.com/jakobschwan123-cmd/Agentic-Factory/pull/1"
---

# B01-02 · Doku von GitLab auf GitHub umstellen

## Ziel

Die Doku passt zu meiner Plattform: Das Repo liegt auf GitHub. Wo es um meinen Code-Host geht, heißt es also Pull Request statt Merge Request und GitHub statt GitLab.

## Kontext

Die Doku entstand, als das Repo noch auf GitLab geplant war. Bis dieses Ticket erledigt ist, steht in `AGENTS.md` ein Übergangshinweis. Betroffen sind `README.md`, `AGENTS.md`, `BOARD.md`, `docs/` und `tickets/`. Offene Entscheidung 9 in `docs/ARCHITEKTUR.md`.

## Akzeptanzkriterien

- [ ] ADR-0002 „GitHub als Code-Host“ in `docs/adr/` angelegt
- [ ] In allen Texten „MR“ durch „PR“ (Pull Request) ersetzt; das Ticket-Feld `mr` heißt `pr`, in der Vorlage, in `docs/TICKETS.md` und in allen Tickets
- [ ] In `docs/SCHNITTSTELLEN.md` umbenannt: `openMergeRequest` → `openPullRequest`, `MergeRequestRef` → `PullRequestRef`, `MrComment` → `PrComment`, `mrId` → `prId`, Event-Typ `mr.commented` → `pr.commented`, Quelle `gitlab` → `github`
- [ ] GitLab-Optionen in B03, B10 und B11 nur dort umbenannt, wo es eindeutig ist, zum Beispiel GitLab-Runner → GitHub-Actions-Runner; die inhaltliche Neubewertung bleibt bei den Spikes in B03 und B11
- [ ] Übergangshinweis in `AGENTS.md` entfernt
- [ ] Alle Links funktionieren, das Mermaid-Diagramm wird weiter angezeigt

## Log

- 2026-12-21 · angelegt. Gutes erstes Ticket, um den Ablauf Orchestrator → Subagent → PR → Review einmal komplett durchzuspielen.
