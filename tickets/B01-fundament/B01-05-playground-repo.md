---
id: B01-05
title: Playground-Repo mit Coupon-Kern anlegen
type: task
status: blocked
difficulty: 2
mode: agent
model: haiku
depends_on: [B01-04]
owner: ""
pr: ""
---

# B01-05 · Playground-Repo mit Coupon-Kern anlegen

## Ziel

Es gibt ein kleines Übungsprojekt mit echtem Code und Tests, an dem die Factory ab Etappe 1 arbeitet. Fehler kosten dort nichts.

## Kontext

Siehe `docs/ARCHITEKTUR.md`, Abschnitt 6, und offene Entscheidung 2. Die Subagents kennen bisher nur Probefälle. Das ist ihr erster Auftrag mit echter Logik.

Entscheidung von Jakob, 2026-12-25: Der Coupon-Kern kann Prozent, Festbetrag und Ablaufdatum, ohne zusätzliche Pakete. Der Mindestbestellwert fehlt absichtlich. Er ist das erste Übungsticket `PG-01`.

**Voraussetzung:** Jakob legt das leere Repo `agent-factory-playground` auf GitHub an und entscheidet, ob es öffentlich oder privat ist.

## Akzeptanzkriterien

Im Repo `agent-factory-playground`:

- [ ] `src/coupon.ts` exportiert `Coupon` und `applyCoupon(totalCents, coupon, now)`:

  ```ts
  type Coupon =
    | { kind: "percent"; code: string; percent: number; expiresAt: string }
    | { kind: "fixed"; code: string; amountCents: number; expiresAt: string };

  type CouponResult = { totalCents: number; applied: boolean };

  function applyCoupon(totalCents: number, coupon: Coupon, now: Date): CouponResult;
  ```

- [ ] Alle Beträge sind ganze Cent. Der Prozent-Rabatt wird mit `Math.round` auf ganze Cent gerundet und dann abgezogen
- [ ] Der Endbetrag wird nie negativ
- [ ] `expiresAt` ist ein ISO-Zeitpunkt. Der Coupon gilt, solange `now` davor liegt; genau zum Zeitpunkt ist er abgelaufen. Dann bleibt der Betrag unverändert und `applied` ist `false`
- [ ] Tests in `src/coupon.test.ts` für Prozent, Rundung, Festbetrag, Festbetrag größer als Bestellwert, abgelaufen und genau zum Ablaufzeitpunkt; `npm test` ruft `node --test` auf und ist grün
- [ ] Keine Abhängigkeiten in `package.json`, `engines` verlangt Node 24
- [ ] `README.md` erklärt Zweck und Testbefehl in wenigen Sätzen
- [ ] `tickets/PG-01-mindestbestellwert.md` im Format der Ticketvorlage, `status: backlog`, ohne Umsetzung

In diesem Repo:

- [ ] ADR zu Umfang und Fachlichkeit des Playgrounds, offene Entscheidung 2 in `docs/ARCHITEKTUR.md` verweist darauf

Node führt TypeScript direkt aus, prüft dabei aber keine Typen. Die Typprüfung ist Teil des späteren TypeScript-Setups.

## Log

- 2026-12-25 · angelegt, mit Jakob zugeschnitten. Dass `node --test` TypeScript ohne Pakete ausführt, ist mit Node 24.7 geprüft.
- 2026-12-25 · `blocked`: wartet auf das leere GitHub-Repo von Jakob.
