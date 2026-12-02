[![make.fun competition](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d)
[![make.fun rank](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d/PandiChang/final-boss-1202/rank.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d/leaderboard)
[![make.fun reward](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d/PandiChang/final-boss-1202/reward.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d)

# Name the Final Boss

Entry for the make.fun bounty [Name the Final Boss](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d).

## Entry

> The Unmaking

中文对照：毁灭本身——“Unmaking”即“把造好的东西拆掉”，Boss 本人就是世界终结的动作。

- Characters: 12 (gate: 1–60)
- Words: 2 (judge: 1–3 words)
- File: `entry.txt` (single line, no trailing newline)

## Why this name

The judge weighs, in order: a real final boss name in one to three
words; epic when spoken aloud; memorable days later; fitting a last
encounter; fresh rather than a blend of familiar fantasy parts.

"The Unmaking" answers all five in two words. It is not a monster in a
castle; it is the act of taking creation apart, so the scale and the
threat are in the name itself and nothing is explained. Spoken aloud
the stress lands on the middle syllable (un-MAY-king): short, hard,
one beat. A player repeating it days later still has a whole concept,
not a string of adjectives. And it does not sit in the lane where most
of the field will be — "Dark Lord", "Shadow King", "Eternal" anything —
so it loses nothing on freshness. It was picked from 27 drafted
candidates; the runner-up ("The Hollow Verdict") is a clean two-word
name too, but "Verdict" takes a beat to parse, while "Unmaking"
lands at once.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
that its length is within the 1–60 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check fails,
the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
