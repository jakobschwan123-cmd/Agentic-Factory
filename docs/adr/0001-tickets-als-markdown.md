# ADR-0001: Tickets als Markdown-Dateien im Repo

Status: vorgeschlagen, angenommen mit dem Merge von B01-01 · Datum: 2026-12-20

## Kontext

Ich will jederzeit sehen, wie weit das Projekt ist und was der Plan ist. Andere Menschen und ihre Agents sollen mitarbeiten können. Später soll die Factory dieselben Tickets lesen und bearbeiten.

## Entscheidung

Ein Index (`BOARD.md`) plus eine Markdown-Datei pro Ticket mit YAML-Frontmatter, gruppiert in einem Ordner pro Baustein (`tickets/Bxx-name/`). Format und Regeln stehen in `docs/TICKETS.md`.

## Alternativen

- **Eine einzige Markdown-Datei mit allen Tickets:** am einfachsten, aber parallele Agents erzeugen Merge-Konflikte, und es gibt keine Historie pro Ticket.
- **GitLab Issues:** gute Integration, aber außerhalb des Repos und für Agents umständlicher zu lesen und zu schreiben.
- **Jira:** Unternehmensstandard, aber Setup und Service-User nötig.

## Folgen

- Plus: versioniert, reviewbar, offline lesbar, maschinenlesbar.
- Plus: Der Markdown-Adapter in B02 liest genau dieses Format; die Factory kann später ihr eigenes Board abarbeiten.
- Minus: `BOARD.md` muss gepflegt werden, später per Skript aus dem Frontmatter.
- Minus: kein Live-Board mit Drag-and-drop.
