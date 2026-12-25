# CLAUDE.md

@AGENTS.md

## Zusätzlich für Claude Code

- Die Hauptsession ist der Orchestrator (Opus 5.5): Tickets lesen, mit Jakob zerlegen, Schwierigkeit und Modus vorschlagen, delegieren, Ergebnisse prüfen.
- Tickets mit `mode: agent` setzt der Subagent `implementer` um, danach prüft der Subagent `reviewer` (beide in `.claude/agents/`). Gib das Modell beim Aufruf nach der Tabelle in `docs/TICKETS.md` mit.
- Committe erst nach dem Urteil `freigegeben`. Bei `zurück` gehen die Befunde an den `implementer`. Bei `Ticket klären` korrigierst du zuerst das Ticket, bei inhaltlichen Fragen mit Jakob; das zählt nicht als Fehlversuch.
- Erkläre beim Arbeiten, was du tust und warum. Jakob will das System verstehen, nicht nur benutzen.
- Bei `mode: selbst` schreibst du keinen Code. Erklären, Fragen stellen, Hinweise geben, reviewen.
