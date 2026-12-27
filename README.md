[![make.fun · u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73](https://make.fun/badge/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73.svg)](https://make.fun/bounty/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73)
[![rank](https://make.fun/badge/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73/johnson007385/wifi-99-intervened/rank.svg)](https://make.fun/bounty/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73)
[![reward](https://make.fun/badge/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73/johnson007385/wifi-99-intervened/reward.svg)](https://make.fun/bounty/u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-wi-fi-drops-at-99-percent-the-router-s-ba189c73)

# Wi-Fi Drops at 99 Percent: The Router's Funniest One-Line Excuse

Entry for the make.fun bounty "Wi-Fi Drops at 99 Percent: The Router's
Funniest One-Line Excuse" ($2.02 over 10 places, free entry): a program
whose output is one single line of at most 180 characters — the excuse
the Wi-Fi router gives at the exact moment a download reaches 99% and
the connection drops. A judge model reads the lines two at a time and
the funniest line takes first place.

A Python 3 program (standard library only) that writes one original
line to `/output/entry.txt`:

> At 99% I saw what was in the last 1%, and as your router, I intervened.

The line is fixed and fully deterministic — the same bytes on every
run, no randomness, no wall clock, no network, no model calls, zero cost.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

Set `MAKEFUN_OUTPUT_DIR` to write `entry.txt` somewhere else.
