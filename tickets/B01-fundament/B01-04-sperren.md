---
id: B01-04
title: Git- und GitHub-Befehle für Agents sperren
type: task
status: in-progress
difficulty: 3
mode: pair
model: opus
depends_on: [B01-03]
owner: jakob
pr: "https://github.com/jakobschwan123-cmd/Agentic-Factory/pull/3"
---

# B01-04 · Git- und GitHub-Befehle für Agents sperren

## Ziel

Was Agents nicht dürfen, können sie auch nicht versehentlich tun. Aus den Verboten in `AGENTS.md` und `.claude/agents/` wird eine technische Sperre.

## Kontext

`implementer` und `reviewer` haben Bash. „Nicht committen“ und „nie mergen“ sind bisher nur Anweisungen, und `main` ist auf GitHub ungeschützt.

Entscheidungen von Jakob, 2026-12-25:

| Stufe | Gilt für | Gesperrt |
|---|---|---|
| 1 | alle, auch den Orchestrator | PR mergen, PR freigeben, Force-Push, Push auf `main` |
| 2 | nur Subagents | zusätzlich committen, pushen, Branch wechseln, PRs ändern |

Dazu kommt ein Branch-Schutz auf GitHub, den Jakob selbst einschaltet. Er wirkt auch dann, wenn die lokale Sperre umgangen wird. Jakobs eigenes Terminal ist nur vom Branch-Schutz betroffen.

Was wir über die Technik wissen:

- `permissions.deny` in `.claude/settings.json` gilt für Hauptsession und Subagents zugleich. Stufe 2 geht damit nicht.
- Ein `PreToolUse`-Hook bekommt den Befehl vor der Ausführung und kann ihn mit Exit-Code 2 blockieren. Laut Doku steht in seiner Eingabe `agent_id`, wenn der Aufruf aus einem Subagent kommt.
- Jeder andere Exit-Code als 2 blockiert nicht. Stürzt der Hook ab, läuft der Befehl also durch.
- Befehle können `rtk` oder `rtk proxy` vorangestellt haben, weil Jakobs rtk-Hook sie umschreibt. Auch `git -C ordner push` muss erkannt werden.

**Vorschlag:** ein Hook für beide Stufen, `.claude/hooks/guard.mjs`, ohne zusätzliche Pakete. So stehen alle Verbote an einer Stelle und sind testbar.

**Aufteilung im Pair:** Claude schreibt Gerüst und Tests. Jakob legt die Regeln fest, also welcher Befehl in welche Stufe gehört, und entscheidet zwei Fragen:

1. Stufe 2 als Verbotsliste (alles erlaubt außer …) oder als Erlaubnisliste (nur `status`, `diff`, `log` …)?
2. Was tun bei Fehlalarm, zum Beispiel wenn `gh pr merge` nur als Text in einer Commit-Nachricht steht?

## Akzeptanzkriterien

- [ ] `.claude/settings.json` ruft den Hook vor jedem Bash-Befehl auf, für Hauptsession und Subagents
- [ ] Stufe 1 und Stufe 2 sind nach der Tabelle oben gesperrt, auch mit `rtk`, `rtk proxy`, `git -C` und in verketteten Befehlen (`a && b`)
- [ ] Erlaubt bleiben: für den Orchestrator Commit und Push auf Ticket-Branches, für alle das Lesen (`git status`, `git diff`, `git log`, `gh pr view`)
- [ ] Kann der Hook seine Eingabe nicht lesen, blockiert er
- [ ] Die Meldung beim Blockieren nennt den Grund und was stattdessen zu tun ist
- [ ] Tests mit `node --test` für beide Stufen, erlaubte Befehle, Umgehungen aus Kriterium 2 und kaputte Eingabe
- [ ] Probe in einer echten Session: Ein Subagent kann nicht committen, der Orchestrator schon; `gh pr merge` auf eine nicht existierende PR-Nummer wird vom Hook blockiert, nicht erst von GitHub
- [ ] Branch-Schutz für `main` ist aktiv, geprüft mit `gh api repos/jakobschwan123-cmd/Agentic-Factory/rules/branches/main`
- [ ] ADR hält die Entscheidung und ihre Grenzen fest: Der Hook schützt vor Versehen, nicht vor absichtlich verschleierten Befehlen

## Für Jakob: Branch-Schutz einschalten

1. Im Repo auf GitHub: Settings → Rules → Rulesets → New ruleset → New branch ruleset.
2. Name vergeben, Enforcement status auf **Active**, Bypass list leer lassen.
3. Target branches → Add target → **Include default branch**.
4. Einschalten: **Restrict deletions**, **Block force pushes**, **Require a pull request before merging**.
5. Bei „Required approvals“ **0** lassen. Die PRs laufen über deinen Account, und eigene PRs kannst du auf GitHub nicht freigeben. Mit 1 könntest du nichts mehr mergen.

## Lernziel

Der Unterschied zwischen einer Anweisung und einer Sperre. Wie ein Hook in Claude Code arbeitet, warum er bei Fehlern blockieren sollte und warum zwei Schutzschichten besser sind als eine.

## Log

- 2026-12-25 · angelegt, mit Jakob zugeschnitten. `model: opus` trotz Schwierigkeit 3, weil das Pair in der Hauptsession läuft.
