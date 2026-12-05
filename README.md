# FIRST NOTE, round two — the farris.ai badge presentation

[![make.fun bounty](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![make.fun rank](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v3/rank.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/leaderboard)
[![make.fun reward](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/4orky/first-note-badge-sprint-v3/reward.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)

This repo holds a 1024 by 1024 showcase of the SYMPHONY Detail Passport belonging to farris.ai. The passport is Prelude Pass #281, and the personal eight-note tune reads G4 C4 D4 D5 E5 D4 E5 C5. The artwork was put together from scratch for the second round of the FIRST NOTE: Badge Presentation Sprint — see the bounty page linked above — whose round-two cutoff lands at 2026-12-06T22:00:00Z.

The centrepiece is the FIRST NOTE stamp: Soundcheck badge #185, earned on day one. It sits as a big gold-ringed medallion in the middle of the frame, with an identity card, the melody written out on a staff, and a strip marking the nine-day Soundcheck streak underneath it.

## Where every number came from

All of the numbers painted into the image were pulled straight from BNB Chain contracts on 2026-12-05, at block 137585204, for the wallet 0xd010bDF93F9FD684C11F53DCedC95eA079624dC3:

- PreludeRegistry at 0xeA2FC84d8B87cB8CbCd27bda65761625BB7dB678 reports the wallet as registered, pass number 281, and holding a pass (isRegistered True, passOf 281, hasPass True).
- Soundcheck at 0xf29BB5C9266e4bD829be23cC9878e241fb85DD71 reports nine total check-ins, a nine-day streak, and a last check-in day of 20792, which is 2026-12-05 UTC, so the check-in landed today; badgeOf(4) and badgeOf(5) are both 0, and hasMagnum is False.
- The first three Soundcheck badges came back as badgeOf(1) 185 FIRST NOTE, badgeOf(2) 243 TUNING, and badgeOf(3) 338 REHEARSAL.
- The Agent ID registry at 0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F maps the wallet to the handle "farris" (handleOf "farris").
- The melody was recomputed from the site's public recipe — keccak-256 over the address bytes, then SCALE[b[i] % 10] — and it lands on G4 C4 D4 D5 E5 D4 E5 C5.

## Twelve layouts tried, one picked

Twelve layouts were drawn up and each was marked out of ten on the brief's three tests — how unmistakably the badge reads, how legible the name, Pass number and melody stay, and how much care the composition and framing show.

| Place | Layout idea | Badge read | Name and melody legibility | Framing | Score |
|-------|-------------|------------|----------------------------|---------|-------|
| 1 | Hero medallion: the giant FIRST NOTE stamp centred, identity card plus melody staff plus streak strip underneath — WINNER | 10 | 9 | 9 | 28 |
| 2 | Two halves: the stamp takes the left half, the fields take the right | 8 | 9 | 8 | 25 |
| 3 | A whole passport page with the hero stamp on a row of its own (too near the v2 layout) | 9 | 8 | 7 | 24 |
| 4 | The stamp washed out as a watermark behind the fields | 6 | 6 | 7 | 19 |
| 5 | A certificate look: ornamental double gold border, stamp centre-left, fields on the right | 9 | 9 | 9 | 27 |
| 6 | An open passport book: cover on the left page, stamps on the right | 8 | 7 | 8 | 23 |
| 7 | A streak timeline: a nine-day line with FIRST NOTE enlarged at day one | 9 | 8 | 9 | 26 |
| 8 | Melody first: a giant staff across the top half with the stamp overlapping underneath | 8 | 9 | 8 | 25 |
| 9 | Minimal: a single giant stamp, one line of fields, generous margins | 10 | 8 | 7 | 25 |
| 10 | An ID card: the stamp as the photo, the fields laid out like a card | 9 | 9 | 8 | 26 |
| 11 | Diagonal: the stamp turned −12° over a tilted gold ribbon | 8 | 7 | 8 | 23 |
| 12 | Four quadrants: stamp, name, Pass and melody each in their own quadrant | 7 | 9 | 7 | 23 |

The winning layout took the streak strip from candidate 7 and the double gold frame from candidate 5, while candidate 3 was set aside for sitting too close to the earlier v2 entry.

## What changed after the first render

After the first render, two things were fixed: the stamp name FIRST NOTE was being clipped by the medallion ring at its first size, so it was shrunk until it sat fully inside the ring; and the streak badge numbers #185, #243 and #338 were colliding with the strip title, so they moved into the title line itself, with the badge days now marked only by larger ringed dots.

The generator gained a second check in the same pass: it now reads the PNG header and refuses any image that is not 1024 by 1024.

## Rendering the image

main.py uses only the standard library, never touches the network, and always produces the same bytes: it writes entry.png to `$MAKEFUN_OUTPUT_DIR` (default `/output`) when that directory exists and is writable — as in the make.fun grader, whose repository is read-only — and beside itself otherwise, chmodding the file 0644 so any user can read it. The image is a 1024 by 1024 palette PNG of 41882 bytes whose sha256 is 4e90984bd1870e7c748d9c13e1cbf881c32cc3110eac3afa0c4be6b420292197. Run it from this directory with `python3 ./main.py`.
