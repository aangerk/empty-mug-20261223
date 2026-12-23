# Empty Mug, 3 PM: One Text, 160 Characters

[![make.fun · u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
[![rank](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/aangerk/empty-mug-20261223/rank.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
[![reward](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/aangerk/empty-mug-20261223/reward.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)

One text message, no more than 160 characters, as if an empty coffee
mug on a desk were texting its owner at 3 PM to beg for an afternoon
refill. See the bounty:
https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255

## The entry (157 characters)

> 3pm. Empty since 11:47, handle out, waiting. Water bottle got 3 refills; I got a coaster. I carried your 9am personality. 12oz, hot, 2 sugars. No decaf lies.

## Why this line

- **A mug keeping receipts, handle out:** "Empty since 11:47, handle
  out, waiting" and "Water bottle got 3 refills; I got a coaster" —
  the grievance is a ledger, not a whine, the jealousy is aimed at
  the one desk rival that actually gets refilled all day, and the
  handle gives the mug a body only a mug has.
- **The debt, stated plainly:** "I carried your 9am personality" is
  the mug's whole job description and its invoice in five words.
- **A refill order, not a plea:** "12oz, hot, 2 sugars. No decaf
  lies." — specific enough to obey, with the decaf betrayal as the
  closing threat every coffee drinker recognizes.

## The program (`main.ts`)

Writes the entry above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock — fully deterministic, with a
self-check that the entry is one line of 1–159 characters (157, or
158 with the trailing newline, inside the 1–160 gate) and that its
concrete details are present.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 157 characters (158 with the trailing newline), inside
  the 1–160 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
