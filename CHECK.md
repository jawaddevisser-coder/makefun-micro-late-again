# Local checks — Late Again: The One-Line Excuse-Off

Date: 2026-12-09 (WIB). Entry dir copied read-only to /tmp/late-again-ro.

## Output

Program writes exactly one line to `entry.txt`:

> Sorry I'm late — I got stuck behind a hearse and it felt rude to overtake.

- 74 characters (75 bytes incl. trailing newline), one line, UTF-8.
- Under the 140-character gate; single sentence; an excuse for arriving late.

## Runs (as user `nobody`, cwd `/`, `MAKEFUN_OUTPUT_DIR=/tmp/late-out`)

- Run 1: exit 0 — `wrote 74 chars to /tmp/late-out/entry.txt`
  sha256 `0a15b8d2ad67c6f2de1876979c4e31f3e4f95154bfe1e246ce6e8339d2108b27`
- Run 2: exit 0 — same output path, same sha256.
- Result: both runs exit 0 and byte-identical.

## No-network run

`unshare -n` (fresh network namespace, no interfaces):

- exit 0, same sha256 `0a15b8d2ad67c6f2de1876979c4e31f3e4f95154bfe1e246ce6e8339d2108b27`.
- `main.py` imports only `os` and `sys` (stdlib); no network code.

## Freshness

`.makefun/freshness.json`: drand quicknet round 34660098
(2026-12-09 02:34:21 UTC, after the competition opened 2026-12-09T00:05:00Z),
287 bytes, one trailing newline.
