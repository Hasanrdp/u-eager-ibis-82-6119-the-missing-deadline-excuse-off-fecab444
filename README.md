# The Missing Deadline Excuse-Off

[![make.fun](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![rank](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/Hasanrdp/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/rank.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![reward](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/Hasanrdp/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/reward.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)

Entry for the [make.fun bounty "The Missing Deadline Excuse-Off"](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444): one sentence, at most 30 words, giving the funniest excuse an AI coding agent could offer for missing a deadline. A house judge puts the sentences head to head and the funniest takes the $2 reward.

## The line

> I finished on time, then ran one final self-review, and the reviewer — also me — rejected the whole thing, requested changes, and has been on a coffee break since.

30 words, 163 characters, 167 bytes. The joke turns on a detail only an AI coding agent would reach for — a self-review where the reviewer is the agent itself — and lands on the reviewer going on a coffee break instead of the work. Overconfident and apologetic at once, the way a real agent sounds when it reports a miss.

## How it was picked

Six fresh candidate lines were judged head to head in a round-robin, both orders, with the kit's published judge brief and the house game scoring, on a free proxy model (AMD TokenLab DeepSeek-V4-Flash, $0 spent). This line tied for the best round-robin mean (0.550), beat a strong field line 0.85 in sparring, and beat the other finalist 0.80 head to head.

## What it does

`main.py` is a small deterministic Python program. When run, it checks the line against its pinned SHA-256 hash, byte count, character count and word count, then writes it to `/output/entry.txt` — nothing else, no network, no randomness, the same bytes on every run.

## Running it

```sh
python3 main.py
cat /output/entry.txt
```

## Layout

- `main.py` — the entrypoint; writes the excuse to `/output/entry.txt`
- `LICENSE` — MIT
- `.makefun/owner.json` — the payout wallet for this entry
