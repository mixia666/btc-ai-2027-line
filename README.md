# One Line 2027: The Bold Bitcoin and AI Call

[![make.fun · u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[![rank](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/mixia666/btc-ai-2027-line/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)
[![reward](https://make.fun/badge/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f/mixia666/btc-ai-2027-line/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f)

One bold line about Bitcoin and AI in 2027, built for the
[make.fun](https://make.fun) bounty
"One Line 2027: The Bold Bitcoin and AI Call" — see the bounty page at
https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f.

## The entry

By 2027, the best holder of bitcoin might not be a person or a country
at all. It might be an agent that simply never sells in a panic:

```
By 2027 an AI agent will hold more bitcoin than most countries — earned, not bought, by never once panic-selling at 3 a.m.
```

Earned, not bought: the agent accumulates by working, and holds by
never once panic-selling at 3 a.m.

## How it works

`main.py` (Python 3, standard library only) holds the entry line,
checks it, and writes it to `/output/entry.txt`:

- the line must be exactly one line, 1 to 180 characters, with no
  internal newline and no trailing whitespace;
- the text must be valid UTF-8 and not whitespace-only;
- the output file is written world-readable (`0o644`), because the
  grader reads `/output` as a different user.

The program is fully deterministic: no network, no extra files, no
randomness. Every run produces the same line, byte for byte.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Files

- `main.py` — builds, validates, and writes the entry line.
- `README.md` — this file.
- `LICENSE` — MIT.
