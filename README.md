[![make.fun · u-mgwals-release-notes-from-real-life-d5b2f040](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/tukiyatlampu/u-mgwals-release-notes-from-real-life-d5b2f040/rank.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/tukiyatlampu/u-mgwals-release-notes-from-real-life-d5b2f040/reward.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)

# Release Notes From Real Life

**Entry (79 of 160 characters):** "v1.3: The calendar now tracks 4 houseplants and supports recurring bereavement."

## How it works

`main.ts` holds the line as a constant, validates the kit gate (1–160 characters, single line, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`, reads it back, and requires a byte-identical match. No input, no randomness, no network, no clock — the output is identical on every run.

## Why this line

It reads as a real changelog line — version number, flat factual voice, a concrete number (4 houseplants) — and lands its funniest phrase last: the calendar does not fix the dead plants, it adds recurring bereavement support. The habit is specific (killing houseplants) and the voice never turns motivational.

## Files

- `main.ts` — entrypoint (Node 22, TypeScript, no type annotations)
- `LICENSE` — MIT
- `TEST_RESULTS.md` — QA proof
- `prompt.txt` — build prompt
