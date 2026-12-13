# Roki scorecard

Updated 2026-12-13 from the full paper record since 2026-10-22 (real prices, real costs, paper money). From Roki's live record, the same one the dashboard shows. Brain version `d63856a4b1f8032d` (approved 2026-11-08).
Not investment advice. Small samples are mostly luck: a rule needs about 20 trades for a first look and 40 for a verdict.

## 1. Rules against their testing

Learning means a rule's live results move toward (or away from) what 5 years of testing said. Roki changes itself only within fixed limits (it can switch trades off and back on, never add rules or size), after 40+ trades for a rule, and every change is a public dated commit.

| Rule | Market | Trades | Won | Result | Avg per trade | Tested | Status |
|---|---|---|---|---|---|---|---|
| Breakout | crypto | 76 | 30 | −$162.62 | -0.21% | 0.20% | On track |
| Gap fade | US stock | 43 | 21 | +$7.98 | 0.18% | 0.13% | On track |
| Extreme-close fade | crypto | 26 | 11 | +$24.35 | -0.40% | 0.05% | On track |
| Extreme-close fade | IN index | 26 | 12 | +₹321 | 0.09% | 0.04% | On track |
| Extreme-close fade | IN stock | 25 | 13 | +₹42 | 0.12% | 0.11% | On track |
| Big-gap fade | US stock | 13 | 7 | +$94.67 | 1.48% | 0.60% | Too early |

## 2. Predictions against their testing

| Question | Calls scored | Right | Hit rate | Tested |
|---|---|---|---|---|
| Night before: will yesterday's high break? | 296 | 215 | 73% | 71%–76% |
| Night before: will yesterday's low break? | 292 | 193 | 66% | 71%–76% |
| At the open: will the gap fill? | 505 | 402 | 80% | 77%–78% |
| At the open: which side of yesterday's close will it end? | 391 | 298 | 76% | 72%–75% |

All markets: 1108 of 1484 calls right (75%). Calls are made only at 60% or more either way. Night-before calls are locked in `predictions/` before their session.

### Calls locked in public before their session

18 of 30 right (60%). Gold: 3 of 3, India: 15 of 27.


## 3. Findings from testing, re-measured live

| Check | From testing | Live | Status |
|---|---|---|---|
| Market calendars are up to date | Each market keeps its own holidays and early closes (NSE, NYSE, CME). A missing holiday makes Roki wait for a session that never opens. | Holiday list ends soon for India (add NSE's next-year list). | differs |
| Winners often go against Roki first | About half of winning gap fades first moved against the entry (by 0.29 of a day's range on average). This is why Roki uses wide stops. | 20 of 94 winners went against Roki first (21%). | differs |
| Fade trades lose most on one-way days | Gap fades lose on trend days (range above 1.5 normal days). No filter found in testing could avoid these days in advance. | 23 of 69 losing fade trades came on one-way days or hit the safety stop. | agrees |
| Big gaps come back to yesterday's close about 3 times in 10 | When the open is more than half a normal day away from yesterday's close, the price touches that close roughly 30-34% of the time; that is the rule's target. | 11 of 43 gap-fade days touched yesterday's close (26%). | agrees |
| Holding to the close costs some winners | Taking profit early or tight stops made every rule worse in testing, so Roki holds to the close and accepts that some trades that were up end down. | 30 of 209 trades were up and then gave it back (14%). | agrees |
| Skip days are worse than normal days | Extreme-close fades on quiet markets, after small days, on Fridays and Sundays lost on new data (−0.12% a trade), so Roki skips them and only records them. | Skip days average 0.08% a trade (90 trades) vs 0.02% on normal days (128). | differs |
| Night before: will yesterday's high break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 215 of 296 (73%). | agrees |
| Night before: will yesterday's low break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 193 of 292 (66%). | agrees |
| At the open: will the gap fill? | Right 77-78% of the time over 5 years of walk-forward testing. | Right 402 of 505 (80%). | agrees |
| At the open: which side of yesterday's close will it end? | Right 72-75% of the time over 5 years of walk-forward testing. | Right 298 of 391 (76%). | agrees |

## 4. Proposed rule changes

None. No rule has met the agreed condition (live average below zero after 40+ counted trades).

## 5. Last 7 trading days

| Day | Trades | Won | Result | Predictions | Lesson |
|---|---|---|---|---|---|
| 2026-12-12 | 3 | 2 | +$2.17 | 0/0 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-10 | 2 | 1 | +₹1,626 · −$10.18 | 28/41 | Fades lose on strong one-way days. Roki tested filters to spot these days in advance; none held up on new data, so these losses are accepted as the rule's cost. |
| 2026-12-09 | 3 | 0 | −₹260 · −$20.05 | 24/42 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-08 | 3 | 0 | −₹1,374 | 31/37 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-07 | 2 | 2 | +$4.65 | 32/43 | A win like this is expected about half the time or a bit more. The rule only pays over many trades, so Roki keeps the size the same every day. |
| 2026-12-04 | 3 | 0 | −$8.99 | 27/41 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-03 | 1 | 0 | −$11.36 | 19/30 | Fades lose on strong one-way days. Roki tested filters to spot these days in advance; none held up on new data, so these losses are accepted as the rule's cost. |

## 6. Red team: does arguing against Roki's plan help?

Before each session the red team names the openings that made the same plan fail in 5 years of that market's history, and locks them in `redteam/` with the calls. After the session, code checks.

| Plans judged | Warning fired | Plan failed when warned | No warning | Plan failed anyway |
|---|---|---|---|---|
| 17 | 7 | 5 (71%) | 10 | 3 (30%) |

Too early: 7 of 20 fired warnings needed before judging the red team.

Latest warnings that fired:

- 2026-11-27 · HDFCBANK · High breaks (62%): opened at 857.9, warned "opens between 851.52 and 858.86 (a little below yesterday's close)". The plan failed: the red team was right.
- 2026-11-27 · INFY · High breaks (63%): opened at 1,179, warned "opens between 1,169.89 and 1,179.07 (a little below yesterday's close)". The plan failed: the red team was right.
- 2026-11-27 · INFY · Low holds (86%): opened at 1,179, warned "opens between 1,169.89 and 1,179.07 (a little below yesterday's close)". The plan worked anyway.
- 2026-11-27 · TCS · High breaks (69%): opened at 2,629.9, warned "opens between 2,606.58 and 2,630.18 (a little below yesterday's close)". The plan failed: the red team was right.
- 2026-11-27 · TCS · Low holds (79%): opened at 2,629.9, warned "opens between 2,606.58 and 2,630.18 (a little below yesterday's close)". The plan worked anyway.

## 7. Same decision, different result

Every closed trade is compared with the most similar earlier trade of the same decision (same rule, market and side) that had the opposite result. Things Roki could see before entering are possible filters; things seen only after entering explain the result but can't be used to decide.

946 comparisons so far. In 203 of them nothing Roki could see before entering was different (normal luck for the rule).

- **2026-12-11 · Extreme-close fade on a skip day: buy DOW (learning-only):** Same decision (Extreme-close fade on a skip day: buy DOW) made +$0.26 on 2026-12-11 and −$2.03 on 2026-11-13. Before entry: opened 0.29× a normal day below yesterday's close on the winning day, opened 0.25× a normal day above yesterday's close on the losing day; the market was normal (1.00× its usual range) on the winning day, the market was lively (1.56× its usual range) on the losing day; yesterday's range was 2.20× normal on the winning day, yesterday's range was 0.63× normal on the losing day; the trade was against the 50-day trend on the winning day, the trade was with the 50-day trend on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-11 · Extreme-close fade on a skip day: buy NVDA (learning-only):** Same decision (Extreme-close fade on a skip day: buy NVDA) made +$3.33 on 2026-12-11 and −$23.53 on 2026-11-06. Before entry: opened right at yesterday's close on the winning day, opened 1.52× a normal day above yesterday's close on the losing day; the market was normal (0.84× its usual range) on the winning day, the market was normal (1.19× its usual range) on the losing day; yesterday's range was 1.35× normal on the winning day, yesterday's range was 2.66× normal on the losing day; yesterday closed at 6% of its range on the winning day, yesterday closed at 1% of its range on the losing day. After entry: the losing day was a one-way trend day; the other was not; the day's move ran against the trade on the losing day only; the price went against Roki first on the winning day only; the day's range was 0.9× normal on the winning day and 1.5× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-11 · Extreme-close fade on a skip day: buy US stock (MSFT and AMZN) (learning-only):** Same decision (Extreme-close fade on a skip day: buy US stock (MSFT and AMZN)) made +$2.57 on 2026-12-11 and −$3.12 on 2026-11-13. Before entry: opened 0.41× a normal day below yesterday's close on the winning day, opened 0.22× a normal day above yesterday's close on the losing day; the market was normal (0.99× its usual range) on the winning day, the market was lively (1.62× its usual range) on the losing day; yesterday's range was 1.85× normal on the winning day, yesterday's range was 0.66× normal on the losing day; the trade was against the 50-day trend on the winning day, the trade was with the 50-day trend on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-11 · Breakout: sell NVDA (learning-only):** Same decision (Breakout: sell NVDA) made +$3.47 on 2026-11-16 and −$4.73 on 2026-12-11. Before entry: opened 0.39× a normal day below yesterday's close on the winning day, opened right at yesterday's close on the losing day; the market was lively (1.64× its usual range) on the winning day, the market was normal (0.84× its usual range) on the losing day; yesterday closed at 38% of its range on the winning day, yesterday closed at 6% of its range on the losing day; Monday on the winning day, Friday on the losing day. After entry: the day's move ran against the trade on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-12 · Extreme-close fade on a skip day: buy BNB (learning-only):** Same decision (Extreme-close fade on a skip day: buy BNB) made +$1.79 on 2026-12-12 and −$10.54 on 2026-12-04. Before entry: the market was lively (1.45× its usual range) on the winning day, the market was normal (0.97× its usual range) on the losing day; yesterday's range was 0.32× normal on the winning day, yesterday's range was 3.26× normal on the losing day; yesterday closed at 100% of its range on the winning day, yesterday closed at 30% of its range on the losing day; Saturday on the winning day, Friday on the losing day. After entry: the day's move ran against the trade on the losing day only; the day's range was 0.2× normal on the winning day and 1.4× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-12 · Extreme-close fade: buy XRP:** Same decision (Extreme-close fade: buy XRP) made +$0.50 on 2026-12-12 and −$12.28 on 2026-11-10. Before entry: the market was normal (1.15× its usual range) on the winning day, the market was quiet (0.80× its usual range) on the losing day; yesterday's range was 0.41× normal on the winning day, yesterday's range was 0.87× normal on the losing day; yesterday closed at 57% of its range on the winning day, yesterday closed at 43% of its range on the losing day; Saturday on the winning day, Tuesday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the day's range was 0.2× normal on the winning day and 1.5× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-12 · Extreme-close fade: buy BTC:** Same decision (Extreme-close fade: buy BTC) made +$3.05 on 2026-12-12 and −$10.61 on 2026-11-14. Before entry: the market was lively (1.59× its usual range) on the winning day, the market was lively (1.28× its usual range) on the losing day; yesterday's range was 0.38× normal on the winning day, yesterday's range was 1.43× normal on the losing day; yesterday closed at 73% of its range on the winning day, yesterday closed at 16% of its range on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the day's range was 0.3× normal on the winning day and 1.3× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-12 · Extreme-close fade: buy SOL:** Same decision (Extreme-close fade: buy SOL) made +$1.95 on 2026-12-08 and −$1.37 on 2026-12-12. Before entry: yesterday closed at 3% of its range on the winning day, yesterday closed at 48% of its range on the losing day; Tuesday on the winning day, Saturday on the losing day. After entry: the day's move ran against the trade on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.

## 8. Patterns from those comparisons, tested on new trades only

A pattern is written down the day it is found (in `learning/patterns.json`) and judged only on trades closed after that day, because any idea looks good on the data it came from.

| Rule | Market | When | Found | Then (inside vs rest) | Since (inside vs rest) | Status |
|---|---|---|---|---|---|---|
| Gap fade (late entry) | US stock | the day before was big | 2026-11-08 | 1.22% (8) vs -0.73% (15) | 0.56% (6) vs 0.12% (19) | Watching |
| Gap fade (late entry) | US stock | the trade was with the longer trend | 2026-11-08 | 0.69% (13) vs -1.01% (10) | -0.17% (9) vs 0.44% (16) | Watching |
| Gap fade (late entry) | US stock | the trade was against the longer trend | 2026-11-08 | -1.01% (10) vs 0.69% (13) | 0.44% (16) vs -0.17% (9) | Watching |
| Gap fade | US stock | the day before was big | 2026-11-08 | 0.95% (10) vs -0.56% (17) | 1.60% (6) vs 0.41% (19) | Watching |
| Breakout | IN index | the market opened in the trade's favour | 2026-11-29 | -0.35% (8) vs 0.23% (34) | 0.04% (3) vs -0.26% (20) | Watching |
| Extreme-close fade | IN index | the day before was big | 2026-11-29 | 0.96% (9) vs -0.54% (12) | - | Watching |
| Gap fade (late entry) | US stock | the market was lively | 2026-12-06 | 0.64% (21) vs -0.25% (24) | 1.27% (1) vs -2.15% (2) | Watching |
| Breakout | crypto | the trade was with the longer trend | 2026-12-06 | 0.45% (105) vs -0.55% (53) | -1.58% (8) vs -0.18% (11) | Watching |
| Breakout | crypto | the trade was against the longer trend | 2026-12-06 | -0.55% (53) vs 0.45% (105) | -0.18% (11) vs -1.58% (8) | Watching |
| Extreme-close fade | crypto | the trade was with the longer trend | 2026-12-06 | -0.17% (16) vs -2.09% (13) | - | Watching |
| Extreme-close fade | crypto | the trade was against the longer trend | 2026-12-06 | -2.09% (13) vs -0.17% (16) | 0.41% (4) vs 0.00% (0) | Watching |
| Extreme-close fade on a skip day | crypto | the day before was big | 2026-12-06 | -2.27% (9) vs 0.08% (15) | - | Watching |
| Extreme-close fade on a skip day | crypto | the trade was with the longer trend | 2026-12-06 | 0.43% (13) vs -2.26% (11) | - | Watching |
| Extreme-close fade on a skip day | crypto | the trade was against the longer trend | 2026-12-06 | -2.26% (11) vs 0.43% (13) | -0.15% (5) vs 0.00% (0) | Watching |
| Breakout | IN index | the trade was with the longer trend | 2026-12-13 | 0.16% (34) vs -0.17% (31) | - | Watching |
| Breakout | IN index | the trade was against the longer trend | 2026-12-13 | -0.17% (31) vs 0.16% (34) | - | Watching |
| Extreme-close fade on a skip day | crypto | the day before was small | 2026-12-13 | 0.56% (8) vs -1.17% (21) | - | Watching |

Rupees and dollars are never added together. Questions: N_H = High breaks, N_L = Low breaks, O_G = Gap fills, O_C = Closes above yesterday's close.
