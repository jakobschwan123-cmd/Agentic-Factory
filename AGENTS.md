# AGENTS.md · Regeln für Agents und Menschen

Dieses Repo baut eine eigene AI Factory. Eigentümer ist Jakob Schwan. Neben dem Ergebnis zählt, dass Jakob jedes Teil versteht. Arbeite so, dass er nachvollziehen kann, was du tust und warum.

**Zuerst lesen:** `README.md` → `BOARD.md` → `docs/TICKETS.md` → zu deinem Ticket den Abschnitt in `docs/ARCHITEKTUR.md` und die Verträge in `docs/SCHNITTSTELLEN.md`.

## Ticket nehmen

1. Nur Tickets mit `status: ready`.
2. Modus beachten:
   - `agent`: darfst du umsetzen.
   - `pair`: nur, wenn Jakob in der Session mitarbeitet.
   - `selbst`: Du schreibst keinen Code. Du erklärst, gibst Hinweise und reviewst.
3. Alle Tickets in `depends_on` müssen `done` sein.
4. Belegen: Branch `B04-03-kurzname` anlegen, sofort einen Draft-PR „B04-03: Titel“ öffnen und im Ticket `status: in-progress`, `owner` und `pr` setzen. Ein offener PR heißt: Das Ticket ist belegt.

## Während der Arbeit

- Bleib im Scope des Tickets. Was dir sonst auffällt, wird ein neues Ticket mit `status: backlog`.
- Verträge in `docs/SCHNITTSTELLEN.md` nicht eigenmächtig ändern. Eine Änderung ist ein eigenes Ticket plus ADR.
- Kleine Commits im Format `B04-03: was und warum`.
- Zu jeder Logik gehören Tests.
- Keine Secrets, Tokens oder echten Personen- und Kundendaten in Code, Tickets, Logs oder Commits.

## Abschluss

- PR-Beschreibung mit diesen Abschnitten: Was · Warum · Wie getestet · Erklärung für Jakob, ohne Vorwissen verständlich · 2–3 Verständnisfragen.
- Ticket: `status: review` und ein Log-Eintrag mit Datum, Ergebnis und verwendetem Modell.
- `BOARD.md` aktualisieren.
- Nie selbst mergen, nie approven, kein Force-Push auf `main`.

## Modellwahl

Nach `difficulty`, Tabelle in `docs/TICKETS.md`. Der Orchestrator delegiert Schwierigkeit 1–3 an Subagents. Schwierigkeit 4–5 bleibt beim Orchestrator oder läuft als `pair` mit Jakob. Scheitert ein Ticket zweimal im Review: eine Stufe höher und im Log vermerken.

## Sprache

Doku, Tickets, Commits und PR-Texte auf Deutsch. Code und Bezeichner auf Englisch, Kommentare und Testnamen dürfen deutsch sein.
