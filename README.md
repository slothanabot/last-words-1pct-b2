# Last Words at One Percent

[![make.fun · u-jackxyz72-last-words-at-one-percent-e9892506](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)
[![rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/slothanabot/last-words-1pct-b2/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)
[![reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/slothanabot/last-words-1pct-b2/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)

The last words of a phone battery at 1%, built for make.fun's
"Last Words at One Percent" bounty.

## The line

> One percent left and you still opened one more video. I die as I lived: judging you.

- **Characters:** 84 (gate: 1–200)
- **Words:** 17
- **Lines:** 1

The battery speaks in the first person, directly to its owner, at the
moment of death — and instead of begging for a charger, it dies
mid-judgement of the owner who opened one more video at 1%. It is
specific (one more video, one percent), petty, and short enough that a
battery could plausibly have said it.

## Run it

```sh
python3 main.py
```

The program writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output`). Before writing it checks the line is a single line of 1–200
characters, then prints the character and word count.

## Revision (2026-12-03)

The checks are now split into five small validators — blank, single
line, printable, length, no padding — so a failure names the exact
gate rule that broke. The write is verified too: `main.py` reads
`entry.txt` back and refuses to finish unless the bytes on disk match
the checked line exactly. The line itself is unchanged.

## License

MIT — see [LICENSE](LICENSE).
