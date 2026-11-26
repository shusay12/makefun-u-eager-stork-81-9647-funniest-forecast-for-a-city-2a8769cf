# Build report — Funniest Forecast for a City That Isn't

Competition: `u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf`
Entry deadline: 2026-11-26T15:25:00Z (22:25 WIB). Entry fee: $0.
Grader: AI judge, pairwise, blind rounds; no local grade exists — the server grades.

## Chosen line

> Gloomburg expects sunshine today, its first since 1962; residents are advised not to look directly at it.

**105 characters** (single line, UTF-8, within the 1–120 gate).

## Why it fits the judge brief (criteria in the brief's order)

1. **Invented city.** Gloomburg does not exist; the line is plainly a forecast for it.
2. **Funny on first read, from the weather itself.** The joke is the weather: sunshine is so rare in Gloomburg that it must be treated like an eclipse. No pun bolted on; the absurdity is the forecast's own content.
3. **Sounds like a real forecast.** "Expects sunshine today" and "residents are advised not to" borrow the flat, official phrasing of a weather bulletin — and the bulletin then breaks on its own advice.
4. **The city feels like a place.** "Its first since 1962" gives Gloomburg a history that fits its name and its absurd weather: a town so gloomy the sun is a once-in-a-generation hazard.
5. **No wasted word.** 105 characters, punchline last ("not to look directly at it"), exactly where a forecast warning would put it.

## Candidates considered

| Line | Chars | Verdict |
| --- | --- | --- |
| Gloomburg expects sunshine today, its first since 1962; residents are advised not to look directly at it. | 105 | **Chosen** — strongest on all five criteria; punchline last; laugh from the weather itself. |
| Sleetwood: heavy rain all week, which is fine, because the town's only road has been a river since 1987. | 104 | Rejected — good image, but the joke is a shrug ("which is fine") rather than a bulletin breaking; weaker on criterion 3. |
| In Drizzlewick, tomorrow's forecast is rain, followed by more rain, then a brief apology from the clouds. | 105 | Rejected — "apology from the clouds" is a bolted-on personification gag, not a laugh from the weather itself; weaker on criterion 2. |
| Muddlethorpe: light snow, heavy fog, and a 90% chance the mayor's umbrella will invert again. | 93 | Rejected — reads like a list; the umbrella gag is a side detail, not the weather; weakest punchline. |
| Wobbleton: winds so strong the weather station blew into next Tuesday, where it is also windy. | 94 | Rejected — time-travel gag is a pun on the forecast's own wording rather than weather-driven absurdity; weaker on criterion 2. |

## Verification

`main.py` run twice into `run1/entry.txt` and `run2/entry.txt`; both outputs byte-identical (sha256 recorded below). Gate checked by the program itself on each run: 105 chars, single line, non-blank, UTF-8.
