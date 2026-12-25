---
id: B01-03
title: Subagents für Umsetzung und Review anlegen
type: task
status: done
difficulty: 2
mode: pair
model: opus
depends_on: [B01-02]
owner: jakob
pr: "https://github.com/jakobschwan123-cmd/Agentic-Factory/pull/2"
---

# B01-03 · Subagents für Umsetzung und Review anlegen

## Ziel

Der Orchestrator delegiert an zwei feste Subagents, `implementer` und `reviewer`, statt jeden Auftrag samt Regeln neu zu schreiben.

## Kontext

Bei B01-02 standen alle Regeln im Auftrag, und die einzige Nacharbeit kam aus einer ungenauen Vorgabe. Feste Subagents bringen die Regeln ihrer Rolle mit. Im Auftrag steht dann nur noch, was am Ticket besonders ist. Siehe `docs/ARCHITEKTUR.md`, Abschnitt B01, und die Modelltabelle in `docs/TICKETS.md`.

Entscheidungen von Jakob, 2026-12-23:

- **Nach Rolle, nicht nach Modellstufe:** Jede Regel steht nur einmal. Der Orchestrator gibt das Modell beim Aufruf nach `difficulty` mit. Eskalation heißt: gleicher Agent, größeres Modell.
- **Der Orchestrator committet:** Subagents lassen Änderungen im Arbeitsverzeichnis liegen. In die Historie kommt nur Geprüftes.
- **Aufteilung im Pair:** Jakob legt die Prüfregeln des Reviewers fest, Claude schreibt das Gerüst und testet. Deshalb `model: opus` trotz Schwierigkeit 2: Das Pair läuft in der Hauptsession.

## Akzeptanzkriterien

- [x] `.claude/agents/implementer.md`: Standardmodell Haiku, bleibt im Scope, committet nicht, meldet Ergebnis und Unsicherheiten zurück
- [x] `.claude/agents/reviewer.md`: Standardmodell Sonnet, ohne Edit und Write, Prüfregeln nach Jakobs Entscheidungen
- [x] Test Reviewer: Er findet in einem Probe-Diff alle absichtlich eingebauten Fehler und gibt einen sauberen Diff frei
- [x] Test Implementer: Er erledigt einen Probeauftrag, ohne zu committen; das Modell lässt sich beim Aufruf überschreiben
- [x] `CLAUDE.md` und `docs/ARCHITEKTUR.md` beschreiben den Aufruf nach Rolle
- [x] `AGENTS.md` regelt die Sprache von Kommentaren und Testnamen, damit der Reviewer sie einheitlich bewertet

## Lernziel

Wie Claude Code Subagents lädt, was ein Subagent beim Start weiß und was nicht, und wie ich meinen Qualitätsmaßstab so aufschreibe, dass ein Agent ihn anwenden kann.

## Log

- 2026-12-23 · angelegt, mit Jakob zugeschnitten
- 2026-12-23 · Aufteilung angepasst: Jakob hat vier Review-Fälle entschieden (Scope, Tests, Kleinigkeiten, Ticketfehler), Opus 5.6 hat daraus die Prüfregeln formuliert. Neu ist das dritte Urteil `Ticket klären`.
- 2026-12-23 · Test in Wegwerf-Kopien des Repos mit einem Probe-Ticket. Reviewer (Sonnet 5.6): fehlerhafter Diff `zurück` mit allen eingebauten Fehlern, sauberer Diff `freigegeben`, widersprüchliches Ticket `Ticket klären`. Implementer: einmal Haiku 5.5 als Standard, einmal Sonnet 5.6 beim Aufruf; beide erfüllen das Ticket und committen nichts. Der erste Reviewer-Durchlauf war ungültig, weil die Session noch die alte Fassung von `reviewer.md` geladen hatte.
- 2026-12-25 · Jakob hat die Prüfregeln abgenommen. Kriterium zu `AGENTS.md` ergänzt: Im Test war derselbe deutsche Kommentar einmal ein Befund und einmal nur ein Hinweis, weil dort nichts zu Kommentaren stand. Mit dieser Ergänzung lief der Reviewer nicht noch einmal. Bereit zum Review, Modell in der Hauptsession: Opus 5.6.
- 2026-12-25 · von Jakob gemergt, Status auf done
