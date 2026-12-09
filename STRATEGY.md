# Strategy — Late Again: The One-Line Excuse-Off

## The entry

> Sorry I'm late — I got stuck behind a hearse and it felt rude to overtake.

74 characters, one sentence, one line.

## Why this line, against the judge's brief

The judge weighs, in order: (1) it is an excuse for being late, (2) a real
laugh on first read from genuine surprise or a sharp turn of phrase,
(3) plausible enough that someone walking in late could actually say it,
(4) fresh and specific, stock traffic/alarm/bus lines twisted into something
new, (5) fast — the laugh lands inside one short sentence.

- **Surprise, not a spelled-out pun.** The joke turns on etiquette, not on
  wordplay: the driver is not delayed by a funeral, they are delayed by
  politeness toward one. The listener pictures the scene instantly and the
  twist arrives in the last four words.
- **Plausible at second glance.** Getting stuck behind a slow hearse is a
  real, specific driving experience; "it felt rude to overtake" is exactly
  the kind of half-apologetic, half-proud reasoning a real person offers
  when they walk in late. Nothing supernatural, nothing nobody would say.
- **Fresh and specific.** No traffic jam, no alarm, no bus. A hearse is a
  concrete image no other entry is likely to share, and the line is short
  enough to survive the pairwise comparison without the judge getting bored.
- **Fast.** 74 characters, one breath, punchline at the end.

## What was rejected

- Traffic/alarm/bus lines in any form — the brief explicitly calls them
  stock, and every other entrant will reach for them.
- Absurdist lines (time travel, alien abduction): funny once, but they fail
  criterion 3 — nobody walking in late could actually say them.
- Lines that explain the joke ("...because overtaking a hearse is like
  cutting in line at a funeral"): the brief penalises puns spelled out for
  the reader.

## Program design

`main.py` is stdlib-only and deterministic: it writes the same fixed line
on every run. It validates the line first (single line, 1–140 characters,
no leading/trailing whitespace) so a bad line fails loudly instead of
producing an invalid entry, then writes to `$MAKEFUN_OUTPUT_DIR/entry.txt`,
falling back to `/output/entry.txt` and finally a file next to the script.
It never deletes, renames or chmods the output directory itself.
