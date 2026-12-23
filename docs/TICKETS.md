# Tickets: Format, Schwierigkeit, Modellwahl, Lernmodus

Stand: 23.12.2026

Jedes Ticket ist eine Markdown-Datei mit Frontmatter. Daran erkennen Menschen und Agents, was zu tun ist, wie schwer es ist, welches Modell passt und wer den Code schreibt.

## Ablage

| Ort | Inhalt |
|---|---|
| `BOARD.md` | Übersicht: Etappen, Bausteine, aktive Tickets |
| `tickets/Bxx-name/README.md` | ein Baustein (Epic): Ziel, Subtask-Ideen, Verständnis-Check |
| `tickets/Bxx-name/Bxx-NN-kurzname.md` | ein Ticket |
| `tickets/_vorlage.md` | Vorlage für neue Tickets |

**IDs:** `B04-03` heißt Baustein B04, Ticket 03. Eine neue Nummer ist die höchste im Ordner plus 1. Weil jeder Baustein eigene Nummern hat, kommen sich parallele Agents selten in die Quere.

## Felder

| Feld | Werte | Bedeutung |
|---|---|---|
| `id` | `B04-03` | eindeutig |
| `title` | Text | kurz, im Imperativ |
| `type` | `story` · `task` · `spike` · `chore` | Ein Spike klärt eine Frage; das Ergebnis ist Wissen, oft ein ADR |
| `status` | siehe unten | |
| `difficulty` | 1–5 | Schwierigkeit, siehe Skala |
| `mode` | `selbst` · `pair` · `agent` | wer den Code schreibt |
| `model` | `haiku` · `sonnet` · `opus` | Vorschlag aus der Schwierigkeit, darf überschrieben werden |
| `depends_on` | Liste von IDs | müssen vorher `done` sein |
| `owner` | `jakob` · `agent:sonnet` · `factory` · … | wer gerade daran arbeitet |
| `pr` | URL | sobald ein PR existiert |

## Status

`backlog` → `refine` → `ready` → `in-progress` → `review` → `done`, dazu `blocked` jederzeit.

| Status | Bedeutung | Später für die Factory (Ebene 2) |
|---|---|---|
| `backlog` | Idee, noch nicht bereit | – |
| `refine` | soll präzisiert und zerlegt werden | startet den Workflow refine |
| `ready` | klar beschrieben, kann losgehen | wartet auf Freigabe |
| `in-progress` | jemand arbeitet daran | mit `owner: factory` startet der Workflow implement |
| `review` | PR ist offen | Kommentare starten den Workflow feedback |
| `done` | gemergt | Loop A hält Learnings fest |
| `blocked` | wartet auf etwas, Grund im Log | – |

Diese Status gelten für meine eigenen Tickets und später für die Tickets, die die Factory bearbeitet. Deshalb kann die Factory eines Tages ihr eigenes Board abarbeiten.

## Schwierigkeit 1–5 und Modellwahl

| Stufe | Merkmale | Beispiele | Modell | Review |
|---|---|---|---|---|
| 1 · trivial | mechanisch, eindeutig, eine Stelle | Config, Umbenennen, Doku nachziehen | Haiku 5.5 | kurzer Blick |
| 2 · klein | klar spezifiziert, wenige Dateien, per Test prüfbar | eine Funktion mit Tests | Haiku 5.5, bei Unsicherheit Sonnet 5.5 | Sonnet 5.5 |
| 3 · mittel | mehrere Dateien, klares Ziel, etwas Kontext nötig | einen Adapter bauen | Sonnet 5.5 | Sonnet 5.5, bei Kernstücken Opus 5.5 |
| 4 · schwer | Schnittstellen- oder Designentscheidung, kniffliges Debugging | Workflow-Schleifen, Locking | Opus 5.5, oder Sonnet 5.5 mit Review durch Opus | Opus 5.5 und Jakob |
| 5 · Architektur | Neuland, weitreichende Folgen | Gesamtarchitektur, Sicherheitsmodell | Opus 5.5, immer `pair` mit Jakob | Jakob |

**Einschätzen mit fünf Fragen**

1. Wie viele Dateien oder Bausteine sind betroffen?
2. Lässt sich das Ergebnis eindeutig prüfen, zum Beispiel per Test?
3. Muss eine Design- oder Schnittstellenentscheidung getroffen werden?
4. Wie teuer ist ein Fehler?
5. Gibt es ein Vorbild im Code, an dem man sich orientieren kann?

**Eskalation:** Scheitert ein Ticket zweimal im Review, steigt es eine Stufe und bekommt ein größeres Modell. Das steht im Log und ist ein Hinweis, die Schwierigkeit künftig anders einzuschätzen.

**Orchestrator:** Opus 5.5 plant, zerlegt, delegiert und prüft Ergebnisse. Selbst schreibt Opus nur Schwierigkeit 4 und 5. Kosten werden gemessen, nicht geschätzt (B12).

## Lernmodus

| Modus | Wer schreibt den Code | Was Claude tut | Typisch für |
|---|---|---|---|
| `selbst` | Jakob | erklärt, gibt Hinweise, reviewt; schreibt keinen Code | Kernstücke: Verträge, Dispatcher, Workflow-Schleifen |
| `pair` | gemeinsam: Claude entwirft Gerüst und Tests, Jakob die Kernlogik, oder umgekehrt | Mentor | mittlere Teile, neue Technik |
| `agent` | ein Agent, Modell nach Schwierigkeit | setzt um und erklärt im PR | Boilerplate, Wiederholtes, Doku |

**Regel:** Auch bei `agent` muss ich danach erklären können, was passiert ist. Jeder PR enthält deshalb eine Erklärung und zwei bis drei Verständnisfragen. Ich beantworte sie kurz im PR, bevor ich merge.

## Definition of Done

- Akzeptanzkriterien erfüllt, Tests grün
- PR-Beschreibung mit Was · Warum · Wie getestet · Erklärung · Verständnisfragen
- Ticket-Status und Log aktualisiert, `BOARD.md` aktualisiert
- Wurde etwas entschieden, liegt ein ADR in `docs/adr/`
- Von Jakob gemergt
