# Roki scorecard

Updated 2026-12-06 from the full paper record since 2026-10-22 (real prices, real costs, paper money). From Roki's live record, the same one the dashboard shows. Brain version `d63856a4b1f8032d` (approved 2026-11-08).
Not investment advice. Small samples are mostly luck: a rule needs about 20 trades for a first look and 40 for a verdict.

## 1. Rules against their testing

Learning means a rule's live results move toward (or away from) what 5 years of testing said. Roki changes itself only within fixed limits (it can switch trades off and back on, never add rules or size), after 40+ trades for a rule, and every change is a public dated commit.

| Rule | Market | Trades | Won | Result | Avg per trade | Tested | Status |
|---|---|---|---|---|---|---|---|
| Breakout | crypto | 76 | 30 | −$162.62 | -0.21% | 0.20% | On track |
| Gap fade | US stock | 40 | 20 | +$25.86 | 0.28% | 0.13% | On track |
| Extreme-close fade | crypto | 23 | 9 | +$22.17 | -0.49% | 0.05% | On track |
| Extreme-close fade | IN index | 23 | 12 | +₹918 | 0.13% | 0.04% | On track |
| Extreme-close fade | IN stock | 23 | 12 | −₹547 | 0.11% | 0.11% | On track |
| Big-gap fade | US stock | 11 | 6 | +$102.37 | 1.89% | 0.60% | Too early |

## 2. Predictions against their testing

| Question | Calls scored | Right | Hit rate | Tested |
|---|---|---|---|---|
| Night before: will yesterday's high break? | 249 | 188 | 76% | 71%–76% |
| Night before: will yesterday's low break? | 247 | 165 | 67% | 71%–76% |
| At the open: will the gap fill? | 428 | 338 | 79% | 77%–78% |
| At the open: which side of yesterday's close will it end? | 337 | 256 | 76% | 72%–75% |

All markets: 947 of 1261 calls right (75%). Calls are made only at 60% or more either way. Night-before calls are locked in `predictions/` before their session.

### Calls locked in public before their session

18 of 30 right (60%). Gold: 3 of 3, India: 15 of 27.


## 3. Findings from testing, re-measured live

| Check | From testing | Live | Status |
|---|---|---|---|
| Market calendars are up to date | Each market keeps its own holidays and early closes (NSE, NYSE, CME). A missing holiday makes Roki wait for a session that never opens. | Holiday list ends soon for India (add NSE's next-year list). | differs |
| Winners often go against Roki first | About half of winning gap fades first moved against the entry (by 0.29 of a day's range on average). This is why Roki uses wide stops. | 18 of 89 winners went against Roki first (20%). | differs |
| Fade trades lose most on one-way days | Gap fades lose on trend days (range above 1.5 normal days). No filter found in testing could avoid these days in advance. | 19 of 61 losing fade trades came on one-way days or hit the safety stop. | agrees |
| Big gaps come back to yesterday's close about 3 times in 10 | When the open is more than half a normal day away from yesterday's close, the price touches that close roughly 30-34% of the time; that is the rule's target. | 11 of 40 gap-fade days touched yesterday's close (28%). | agrees |
| Holding to the close costs some winners | Taking profit early or tight stops made every rule worse in testing, so Roki holds to the close and accepts that some trades that were up end down. | 30 of 196 trades were up and then gave it back (15%). | agrees |
| Skip days are worse than normal days | Extreme-close fades on quiet markets, after small days, on Fridays and Sundays lost on new data (−0.12% a trade), so Roki skips them and only records them. | Skip days average -0.02% a trade (67 trades) vs -0.04% on normal days (113). | differs |
| Night before: will yesterday's high break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 188 of 249 (76%). | agrees |
| Night before: will yesterday's low break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 165 of 247 (67%). | agrees |
| At the open: will the gap fill? | Right 77-78% of the time over 5 years of walk-forward testing. | Right 338 of 428 (79%). | agrees |
| At the open: which side of yesterday's close will it end? | Right 72-75% of the time over 5 years of walk-forward testing. | Right 256 of 337 (76%). | agrees |

## 4. Proposed rule changes

None. No rule has met the agreed condition (live average below zero after 40+ counted trades).

## 5. Last 7 trading days

| Day | Trades | Won | Result | Predictions | Lesson |
|---|---|---|---|---|---|
| 2026-12-04 | 3 | 0 | −$8.99 | 26/40 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-03 | 1 | 0 | −$11.36 | 18/28 | Fades lose on strong one-way days. Roki tested filters to spot these days in advance; none held up on new data, so these losses are accepted as the rule's cost. |
| 2026-12-02 | 2 | 1 | +₹408 | 32/42 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-12-01 | 3 | 2 | +₹571 | 26/36 | On quiet days the move is smaller than the charges. That is why Roki skips quiet markets for the extreme-close rule. |
| 2026-11-30 | 1 | 1 | +₹865 | 33/47 | A win like this is expected about half the time or a bit more. The rule only pays over many trades, so Roki keeps the size the same every day. |
| 2026-11-27 | 3 | 1 | +$0.27 | 37/42 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-11-26 | 3 | 0 | −$4.03 | 11/15 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |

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

792 comparisons so far. In 168 of them nothing Roki could see before entering was different (normal luck for the rule).

- **2026-12-04 · Gap fade (late entry): buy NVDA (learning-only):** Same decision (Gap fade (late entry): buy NVDA) made +$6.22 on 2026-11-25 and −$1.59 on 2026-12-04. Before entry: the market was lively (1.80× its usual range) on the winning day, the market was lively (1.42× its usual range) on the losing day; Wednesday on the winning day, Friday on the losing day. After entry: the day's move ran against the trade on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-04 · Breakout: buy GOLD (learning-only):** Same decision (Breakout: buy GOLD) made +$1.21 on 2026-12-04 and −$10.50 on 2026-11-03. Before entry: the market was lively (1.35× its usual range) on the winning day, the market was normal (0.82× its usual range) on the losing day; Friday on the winning day, Tuesday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-04 · Breakout: sell DOW (learning-only):** Same decision (Breakout: sell DOW) made +$5.79 on 2026-10-30 and −$0.50 on 2026-12-04. Before entry: the market was normal (1.07× its usual range) on the winning day, the market was lively (1.37× its usual range) on the losing day; the trade was against the 50-day trend on the winning day, the trade was with the 50-day trend on the losing day. After entry: the day's range was 1.8× normal on the winning day and 0.9× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-04 · Breakout: sell JPM (learning-only):** Same decision (Breakout: sell JPM) made +$5.76 on 2026-11-16 and −$0.81 on 2026-12-04. Before entry: the trade was against the 50-day trend on the winning day, the trade was with the 50-day trend on the losing day; Monday on the winning day, Friday on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-04 · Breakout: sell ETH (learning-only):** Same decision (Breakout: sell ETH) made +$10.80 on 2026-12-04 and −$0.53 on 2026-11-05. Before entry: yesterday's range was 2.40× normal on the winning day, yesterday's range was 3.36× normal on the losing day; Friday on the winning day, Thursday on the losing day. After entry: the losing day was a one-way trend day; the other was not; the price went against Roki first on the losing day only; the day's range was 3.6× normal on the winning day and 2.8× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-05 · Breakout: sell ETH (learning-only):** Same decision (Breakout: sell ETH) made +$0.21 on 2026-12-05 and −$7.29 on 2026-11-06. Before entry: yesterday's range was 3.55× normal on the winning day, yesterday's range was 2.78× normal on the losing day; Saturday on the winning day, Friday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the day's range was 1.7× normal on the winning day and 0.4× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-05 · Breakout: sell BTC (learning-only):** Same decision (Breakout: sell BTC) made +$25.91 on 2026-12-04 and −$6.93 on 2026-12-05. Before entry: the market was normal (1.17× its usual range) on the winning day, the market was lively (1.44× its usual range) on the losing day; yesterday's range was 3.43× normal on the winning day, yesterday's range was 3.83× normal on the losing day; Friday on the winning day, Saturday on the losing day. After entry: the day's range was 3.9× normal on the winning day and 1.3× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-12-05 · Breakout: sell BNB (learning-only):** Same decision (Breakout: sell BNB) made +$34.81 on 2026-12-04 and −$5.23 on 2026-12-05. Before entry: the market was normal (0.97× its usual range) on the winning day, the market was lively (1.29× its usual range) on the losing day; yesterday's range was 3.26× normal on the winning day, yesterday's range was 4.89× normal on the losing day; Friday on the winning day, Saturday on the losing day. After entry: the winning day was a one-way trend day; the other was not; the price went against Roki first on the losing day only; the day's range was 4.8× normal on the winning day and 1.2× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.

## 8. Patterns from those comparisons, tested on new trades only

A pattern is written down the day it is found (in `learning/patterns.json`) and judged only on trades closed after that day, because any idea looks good on the data it came from.

| Rule | Market | When | Found | Then (inside vs rest) | Since (inside vs rest) | Status |
|---|---|---|---|---|---|---|
| Gap fade (late entry) | US stock | the day before was big | 2026-11-08 | 1.22% (8) vs -0.73% (15) | 0.56% (6) vs 0.33% (16) | Watching |
| Gap fade (late entry) | US stock | the trade was with the longer trend | 2026-11-08 | 0.69% (13) vs -1.01% (10) | 0.03% (8) vs 0.60% (14) | Watching |
| Gap fade (late entry) | US stock | the trade was against the longer trend | 2026-11-08 | -1.01% (10) vs 0.69% (13) | 0.60% (14) vs 0.03% (8) | Watching |
| Gap fade | US stock | the day before was big | 2026-11-08 | 0.95% (10) vs -0.56% (17) | 1.60% (6) vs 0.70% (16) | Watching |
| Breakout | IN index | the market opened in the trade's favour | 2026-11-29 | -0.35% (8) vs 0.23% (34) | 0.04% (3) vs -0.62% (5) | Watching |
| Extreme-close fade | IN index | the day before was big | 2026-11-29 | 0.96% (9) vs -0.54% (12) | - | Watching |
| Gap fade (late entry) | US stock | the market was lively | 2026-12-06 | 0.64% (21) vs -0.25% (24) | - | Watching |
| Breakout | crypto | the trade was with the longer trend | 2026-12-06 | 0.45% (105) vs -0.55% (53) | - | Watching |
| Breakout | crypto | the trade was against the longer trend | 2026-12-06 | -0.55% (53) vs 0.45% (105) | - | Watching |
| Extreme-close fade | crypto | the trade was with the longer trend | 2026-12-06 | -0.17% (16) vs -2.09% (13) | - | Watching |
| Extreme-close fade | crypto | the trade was against the longer trend | 2026-12-06 | -2.09% (13) vs -0.17% (16) | - | Watching |
| Extreme-close fade on a skip day | crypto | the day before was big | 2026-12-06 | -2.27% (9) vs 0.08% (15) | - | Watching |
| Extreme-close fade on a skip day | crypto | the trade was with the longer trend | 2026-12-06 | 0.43% (13) vs -2.26% (11) | - | Watching |
| Extreme-close fade on a skip day | crypto | the trade was against the longer trend | 2026-12-06 | -2.26% (11) vs 0.43% (13) | - | Watching |

Rupees and dollars are never added together. Questions: N_H = High breaks, N_L = Low breaks, O_G = Gap fills, O_C = Closes above yesterday's close.
