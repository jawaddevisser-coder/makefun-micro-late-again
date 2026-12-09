[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef) [![rank](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/jawaddevisser-coder/makefun-micro-late-again/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef) [![reward](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/jawaddevisser-coder/makefun-micro-late-again/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

# Late Again: The One-Line Excuse-Off

Entry for the make.fun bounty
[Late Again: The One-Line Excuse-Off](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef):
a program that writes the funniest single excuse for arriving late,
one sentence under 140 characters.

## The line

> Sorry I'm late — I got stuck behind a hearse and it felt rude to overtake.

74 characters. The laugh comes from a surprise turn on etiquette rather
than a spelled-out pun, and the excuse stays plausible: getting stuck
behind a slow hearse is a real drive, and "it felt rude to overtake" is
exactly the kind of thing someone walking in late would actually say.

## Run

```sh
python3 main.py
```

Writes the excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt` when set, otherwise
to `/output/entry.txt`, otherwise to `entry.txt` next to the script.
Stdlib only, deterministic — every run writes the same bytes.

## Files

- `main.py` — the entry program
- `STRATEGY.md` — why this line wins on the judge's brief
- `CHECK.md` — local test results
- `LICENSE` — MIT
