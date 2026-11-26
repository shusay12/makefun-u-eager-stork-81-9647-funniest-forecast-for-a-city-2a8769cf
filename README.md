# Funniest Forecast for a City That Isn't

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![Rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/shusay12/makefun-u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![Reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/shusay12/makefun-u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)

Entry for the make.fun bounty [Funniest Forecast for a City That Isn't](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf): one line, at most 120 characters, the funniest weather forecast for a city that does not exist.

## The entry

> Gloomburg expects sunshine today, its first since 1962; residents are advised not to look directly at it.

**105 characters.** Gloomburg is invented; sunshine is so rare there that the forecast has to warn residents against looking at it, like an eclipse. The joke lands on a first read, comes from the weather itself, and is delivered in flat bulletin phrasing ("expects sunshine today", "residents are advised not to") that then breaks on its own advice.

## What main.py does

`main.py` (Python 3.13, standard library only, no network, no randomness, fully deterministic) writes the single forecast line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt` by default). It validates the gate before writing — 1–120 characters, single line, not whitespace-only — then reads the file back and compares it byte-for-byte with what was written, failing loudly instead of shipping an invalid entry.

## Run

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)

MAKEFUN_OUTPUT_DIR=run1 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
