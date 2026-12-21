# Agent Factory

Meine eigene AI Factory: Agents refinen Tickets, setzen sie um und reviewen sie. Ich baue sie Schritt für Schritt selbst, damit ich jedes Teil verstehe und eigene Entscheidungen treffen kann.

## Stand

Etappe 0 · Fundament. Der aktuelle Stand steht immer in [BOARD.md](BOARD.md).

## Wo steht was

| Datei | Inhalt |
|---|---|
| [BOARD.md](BOARD.md) | Etappen, Bausteine, aktive Tickets, Entscheidungen |
| [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md) | Bausteine, Zusammenspiel, Optionen, Etappen |
| [docs/SCHNITTSTELLEN.md](docs/SCHNITTSTELLEN.md) | Verträge zwischen den Bausteinen |
| [docs/TICKETS.md](docs/TICKETS.md) | Ticket-Format, Schwierigkeit, Modellwahl, Lernmodus |
| [AGENTS.md](AGENTS.md) | Regeln für Agents und Menschen |
| [tickets/](tickets/) | ein Ordner pro Baustein, eine Datei pro Ticket |
| [docs/adr/](docs/adr/) | Architekturentscheidungen |

## Mitarbeiten, als Mensch oder Agent

1. `BOARD.md` lesen und ein Ticket mit `status: ready` wählen.
2. `AGENTS.md` befolgen: Branch anlegen, Draft-MR öffnen, Ticket belegen.
3. Umsetzen und den MR zum Review stellen. Gemergt wird nur von mir.

## Grundsätze

Deterministisch, wo möglich · der Mensch merged · Bausteine vor Orchestrierung · messbar ab dem ersten Lauf · Verständnis vor Tempo. Details in [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md).
