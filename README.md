# first-note-badge-sprint-v3

[![make.fun · u-akun-cuan-first-note-badge-presentation-sprint-43a29b52](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![rank](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v3/rank.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![reward](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v3/reward.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)

A 1024x1024 presentation of the SYMPHONY Detail Passport for **farris.ai** —
Prelude Pass **#281**, personal 8-note melody **G4 C4 D4 D5 E5 D4 E5 C5** — built
fresh for round 2 of the
[FIRST NOTE: Badge Presentation Sprint](https://make.fun/c/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
(round 2 cutoff 2026-12-06T22:00:00Z). The **FIRST NOTE** stamp (Soundcheck
badge **#185**, day 1, earned) is the centrepiece: a large gold-ringed
medallion, with an identity card, the melody on a staff, and a 9-day
Soundcheck streak strip beneath it.

Every value in the picture was read live from the BNB Chain contracts on
2026-12-05 at block 137585204 (wallet
`0xd010bDF93F9FD684C11F53DCedC95eA079624dC3`):
- PreludeRegistry `0xeA2FC84d8B87cB8CbCd27bda65761625BB7dB678`:
  `isRegistered` → True, `passOf` → 281, `hasPass` → True
- Soundcheck `0xf29BB5C9266e4bD829be23cC9878e241fb85DD71`:
  `totalCheckInsOf` → 9, `streakOf` → 9, `lastCheckInDayOf` → 20792
  (2026-12-05 UTC, so checked in today), `badgeOf(1)` → 185 FIRST NOTE,
  `badgeOf(2)` → 243 TUNING, `badgeOf(3)` → 338 REHEARSAL, `badgeOf(4)` → 0,
  `hasMagnum` → False
- Agent ID registry `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`:
  `handleOf` → "farris"
- Melody recomputed from the site's public recipe (keccak-256 of the address
  bytes, `SCALE[b[i] % 10]`): G4 C4 D4 D5 E5 D4 E5 C5.

## Composition — 12 original candidates, scored against the brief

Each candidate was scored out of 10 on the brief's three tests: how
unmistakably the badge reads, how legible the name / Pass number / melody
stay, and how much care the composition and framing show.

| # | Candidate | Badge | Legibility | Composition | Total |
|---|-----------|-------|------------|-------------|-------|
| 1 | **Hero medallion: giant FIRST NOTE stamp centre, identity card + melody staff + streak strip below — WINNER** | 10 | 9 | 9 | **28** |
| 2 | Split halves: stamp left, fields right | 8 | 9 | 8 | 25 |
| 3 | Full passport page, hero stamp centred on its own row (close to the v2 layout) | 9 | 8 | 7 | 24 |
| 4 | Stamp as a faded watermark behind the fields | 6 | 6 | 7 | 19 |
| 5 | Certificate: ornamental double gold border, stamp centre-left, fields right | 9 | 9 | 9 | 27 |
| 6 | Passport book spread: cover page left, stamps page right | 8 | 7 | 8 | 23 |
| 7 | Streak timeline: 9-day line, FIRST NOTE enlarged at day 1 | 9 | 8 | 9 | 26 |
| 8 | Melody first: giant staff across the top half, stamp overlapping below | 8 | 9 | 8 | 25 |
| 9 | Minimal: one giant stamp, one line of fields, wide margins | 10 | 8 | 7 | 25 |
| 10 | ID card: stamp as the photo, fields like a card | 9 | 9 | 8 | 26 |
| 11 | Diagonal: stamp rotated −12° over a tilted gold ribbon | 8 | 7 | 8 | 23 |
| 12 | Four-quadrant grid: stamp, name, Pass, melody each in a quadrant | 7 | 9 | 7 | 23 |

Candidate 1 won and borrowed the streak strip from candidate 7 and the
double gold frame from candidate 5. Candidate 3 was rejected for being too
close to the earlier v2 entry.

## Revision pass

One real revision after the first render: the stamp name "FIRST NOTE" was
clipped by the medallion ring at its first size, so it was shrunk to fit
fully inside the ring; and the streak badge numbers (#185 / #243 / #338)
were colliding with the strip title, so they moved into the title line and
the badge days are now marked only by larger ringed dots.

## Run it

`main.py` is stdlib-only, makes no network calls, and is deterministic:
it writes `entry.png` (1024x1024, palette PNG, 41882 bytes, sha256
`4e90984bd1870e7c748d9c13e1cbf881c32cc3110eac3afa0c4be6b420292197`)
next to itself, byte-identical on every run.

```sh
python3 main.py
```
