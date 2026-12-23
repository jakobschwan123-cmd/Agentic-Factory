# ADR-0002: GitHub als Code-Host

Status: vorgeschlagen, angenommen mit dem Merge von B01-02 · Datum: 2026-12-23

## Kontext

Die Doku entstand, als das Repo noch auf GitLab geplant war. Das Repo liegt auf GitHub, weil es eine studentische Arbeit ist. Der Code-Host nimmt die Ergebnisse der Factory auf (Branch, Pull Request, Kommentare, Baustein B11). Die Begriffe und Verträge in der Doku sollen zu dem Host passen, auf dem das Repo tatsächlich liegt.

## Entscheidung

GitHub ist der Code-Host. Die Doku spricht deshalb von Pull Requests (PR) statt Merge Requests (MR). Das Ticket-Feld `mr` heißt `pr`.

Der Kern kennt weiterhin nur den Port `CodeHost`. GitHub ist ein Adapter, wie Markdown und Jira bei den Tickets.

Die Verträge in [SCHNITTSTELLEN.md](../SCHNITTSTELLEN.md) werden umbenannt: `openMergeRequest` → `openPullRequest`, `MergeRequestRef` → `PullRequestRef`, `MrComment` → `PrComment`, `mrId` → `prId`, Event-Typ `mr.commented` → `pr.commented`, Quelle `gitlab` → `github`.

## Alternativen

- **GitLab:** der ursprüngliche Plan, als die Doku entstand. Verworfen, weil das Repo auf GitHub liegt.

## Folgen

- Plus: Die Begriffe passen zum tatsächlichen Repo.
- Plus: Die Umbenennung ist jetzt billig, weil noch kein Code an den Verträgen hängt.
- Minus: Die Optionen in B03, B10 und B11 wurden für GitLab bewertet und müssen für GitHub neu bewertet werden, etwa GitHub Actions, `gh` und die GitHub-API; in B10 und B11 sind bisher nur die Namen angepasst. Das geschieht in Spikes vor Etappe 4.
