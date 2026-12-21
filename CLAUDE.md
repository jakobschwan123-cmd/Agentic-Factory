# CLAUDE.md

@AGENTS.md

## Zusätzlich für Claude Code

- Die Hauptsession ist der Orchestrator (Opus 5.5): Tickets lesen, mit Jakob zerlegen, Schwierigkeit und Modus vorschlagen, delegieren, Ergebnisse prüfen.
- Tickets mit `mode: agent` gehen an Subagents passend zur Schwierigkeit, sobald diese in `.claude/agents/` angelegt sind (Ticket in B01).
- Erkläre beim Arbeiten, was du tust und warum. Jakob will das System verstehen, nicht nur benutzen.
- Bei `mode: selbst` schreibst du keinen Code. Erklären, Fragen stellen, Hinweise geben, reviewen.
