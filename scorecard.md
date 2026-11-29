# Roki scorecard

Updated 2026-11-29 from the full paper record since 2026-10-22 (real prices, real costs, paper money). From Roki's live record, the same one the dashboard shows. Brain version `d63856a4b1f8032d` (approved 2026-11-08).
Not investment advice. Small samples are mostly luck: a rule needs about 20 trades for a first look and 40 for a verdict.

## 1. Rules against their testing

Learning means a rule's live results move toward (or away from) what 5 years of testing said. Roki changes itself only within fixed limits (it can switch trades off and back on, never add rules or size), after 40+ trades for a rule, and every change is a public dated commit.

| Rule | Market | Trades | Won | Result | Avg per trade | Tested | Status |
|---|---|---|---|---|---|---|---|
| Breakout | crypto | 76 | 30 | −$162.62 | -0.21% | 0.20% | On track |
| Gap fade | US stock | 38 | 20 | +$33.07 | 0.35% | 0.13% | On track |
| Extreme-close fade | crypto | 22 | 9 | +$33.53 | -0.31% | 0.05% | On track |
| Extreme-close fade | IN index | 21 | 10 | +₹275 | 0.10% | 0.04% | On track |
| Extreme-close fade | IN stock | 19 | 10 | −₹1,748 | -0.05% | 0.11% | Too early |
| Big-gap fade | US stock | 10 | 6 | +$104.15 | 2.15% | 0.60% | Too early |

## 2. Predictions against their testing

| Question | Calls scored | Right | Hit rate | Tested |
|---|---|---|---|---|
| Night before: will yesterday's high break? | 210 | 162 | 77% | 71%–76% |
| Night before: will yesterday's low break? | 211 | 142 | 67% | 71%–76% |
| At the open: will the gap fill? | 366 | 293 | 80% | 77%–78% |
| At the open: which side of yesterday's close will it end? | 281 | 215 | 77% | 72%–75% |

All markets: 812 of 1068 calls right (76%). Calls are made only at 60% or more either way. Night-before calls are locked in `predictions/` before their session.

### Calls locked in public before their session

18 of 30 right (60%). Gold: 3 of 3, India: 15 of 27.


## 3. Findings from testing, re-measured live

| Check | From testing | Live | Status |
|---|---|---|---|
| Market calendars are up to date | Each market keeps its own holidays and early closes (NSE, NYSE, CME). A missing holiday makes Roki wait for a session that never opens. | Holiday list ends soon for India (add NSE's next-year list). | differs |
| Winners often go against Roki first | About half of winning gap fades first moved against the entry (by 0.29 of a day's range on average). This is why Roki uses wide stops. | 18 of 85 winners went against Roki first (21%). | differs |
| Fade trades lose most on one-way days | Gap fades lose on trend days (range above 1.5 normal days). No filter found in testing could avoid these days in advance. | 18 of 55 losing fade trades came on one-way days or hit the safety stop. | agrees |
| Big gaps come back to yesterday's close about 3 times in 10 | When the open is more than half a normal day away from yesterday's close, the price touches that close roughly 30-34% of the time; that is the rule's target. | 11 of 38 gap-fade days touched yesterday's close (29%). | agrees |
| Holding to the close costs some winners | Taking profit early or tight stops made every rule worse in testing, so Roki holds to the close and accepts that some trades that were up end down. | 30 of 186 trades were up and then gave it back (16%). | agrees |
| Skip days are worse than normal days | Extreme-close fades on quiet markets, after small days, on Fridays and Sundays lost on new data (−0.12% a trade), so Roki skips them and only records them. | Skip days average 0.15% a trade (54 trades) vs 0.07% on normal days (100). | differs |
| Night before: will yesterday's high break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 162 of 210 (77%). | agrees |
| Night before: will yesterday's low break? | Right 71-76% of the time over 5 years of walk-forward testing. | Right 142 of 211 (67%). | agrees |
| At the open: will the gap fill? | Right 77-78% of the time over 5 years of walk-forward testing. | Right 293 of 366 (80%). | agrees |
| At the open: which side of yesterday's close will it end? | Right 72-75% of the time over 5 years of walk-forward testing. | Right 215 of 281 (77%). | agrees |

## 4. Proposed rule changes

None. No rule has met the agreed condition (live average below zero after 40+ counted trades).

## 5. Last 7 trading days

| Day | Trades | Won | Result | Predictions | Lesson |
|---|---|---|---|---|---|
| 2026-11-27 | 3 | 1 | +$0.27 | 37/42 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-11-26 | 3 | 0 | −$4.03 | 11/15 | The day kept going in yesterday's direction. Roki's edge is small (a few tenths of a percent per trade), so runs of days like this happen and are survived by keeping each trade small. |
| 2026-11-25 | 9 | 9 | +₹2,782 · +$20.81 | 25/31 | A win like this is expected about half the time or a bit more. The rule only pays over many trades, so Roki keeps the size the same every day. |
| 2026-11-23 | 6 | 5 | +₹5,827 · +$8.15 | 21/25 | Roki holds to the close on purpose: in testing, taking profit early or using tight stops cut the winners more than it saved, so some trades that were up end down. |
| 2026-11-17 | 4 | 0 | −$21.49 | 41/47 | Roki holds to the close on purpose: in testing, taking profit early or using tight stops cut the winners more than it saved, so some trades that were up end down. |
| 2026-11-16 | 3 | 3 | +$7.01 | 29/49 | A win like this is expected about half the time or a bit more. The rule only pays over many trades, so Roki keeps the size the same every day. |
| 2026-11-14 | 1 | 0 | −$10.61 | 0/0 | Fades lose on strong one-way days. Roki tested filters to spot these days in advance; none held up on new data, so these losses are accepted as the rule's cost. |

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

654 comparisons so far. In 131 of them nothing Roki could see before entering was different (normal luck for the rule).

- **2026-11-27 · Gap fade (late entry): sell SILVER (learning-only):** Same decision (Gap fade (late entry): sell SILVER) made +$2.39 on 2026-11-27 and −$6.99 on 2026-11-09. Before entry: opened 1.87× a normal day above yesterday's close on the winning day, opened 0.72× a normal day above yesterday's close on the losing day; the market was lively (1.25× its usual range) on the winning day, the market was quiet (0.77× its usual range) on the losing day; yesterday's range was 2.42× normal on the winning day, yesterday's range was 0.88× normal on the losing day; Friday on the winning day, Monday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the day's range was 0.5× normal on the winning day and 1.1× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-11-27 · Breakout: sell US OIL (learning-only):** Same decision (Breakout: sell US OIL) made +$2.89 on 2026-11-27 and −$8.49 on 2026-11-12. Before entry: the market was quiet (0.70× its usual range) on the winning day, the market was normal (1.14× its usual range) on the losing day; yesterday closed at 91% of its range on the winning day, yesterday closed at 21% of its range on the losing day; Friday on the winning day, Thursday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-11-27 · Gap fade (late entry): sell AMZN (learning-only):** Same decision (Gap fade (late entry): sell AMZN) made +$17.04 on 2026-11-02 and −$5.35 on 2026-11-27. Before entry: yesterday's range was 2.02× normal on the winning day, yesterday's range was 1.17× normal on the losing day; Monday on the winning day, Friday on the losing day. After entry: the day's range was 1.8× normal on the winning day and 0.7× on the losing day. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-11-27 · Gap fade (late entry): sell MSFT (learning-only):** Same decision (Gap fade (late entry): sell MSFT) made +$0.13 on 2026-11-27 and −$3.19 on 2026-11-09. Before entry: opened 0.60× a normal day above yesterday's close on the winning day, opened 0.89× a normal day above yesterday's close on the losing day; yesterday closed at 78% of its range on the winning day, yesterday closed at 44% of its range on the losing day; the trade was with the 50-day trend on the winning day, the trade was against the 50-day trend on the losing day; Friday on the winning day, Monday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the price came back to yesterday's close on the winning day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-11-27 · Breakout: sell BNB (learning-only):** Same decision (Breakout: sell BNB) made +$0.27 on 2026-11-08 and −$4.63 on 2026-11-27. Before entry: yesterday's range was 0.14× normal on the winning day, yesterday's range was 0.57× normal on the losing day; Sunday on the winning day, Friday on the losing day. After entry: the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only. Something Roki could see before entering was different, so it goes on the pattern list. One pair proves nothing: the pattern is tested on new trades before any rule change.
- **2026-11-27 · Breakout: sell XRP (learning-only):** Same decision (Breakout: sell XRP) made +$21.35 on 2026-11-14 and −$3.72 on 2026-11-27. Before entry: Saturday on the winning day, Friday on the losing day. After entry: the winning day was a one-way trend day; the other was not; the day's move ran against the trade on the losing day only; the price went against Roki first on the losing day only; the day's range was 2.1× normal on the winning day and 1.0× on the losing day. Nothing Roki could see before entering was different, so this looks like the rule's normal luck, not a mistake.
- **2026-11-28 · Breakout: buy SOL (learning-only):** Same decision (Breakout: buy SOL) made +$6.34 on 2026-11-17 and −$4.69 on 2026-11-28. Before entry: Tuesday on the winning day, Saturday on the losing day. After entry: the day's move ran against the trade on the losing day only; the day's range was 1.1× normal on the winning day and 0.5× on the losing day. Nothing Roki could see before entering was different, so this looks like the rule's normal luck, not a mistake.
- **2026-11-28 · Breakout: sell XRP (learning-only):** Same decision (Breakout: sell XRP) made +$21.35 on 2026-11-14 and −$1.42 on 2026-11-28. Before entry the two days looked the same. After entry: the winning day was a one-way trend day; the other was not; the day's range was 2.1× normal on the winning day and 0.4× on the losing day. Nothing Roki could see before entering was different, so this looks like the rule's normal luck, not a mistake.

## 8. Patterns from those comparisons, tested on new trades only

A pattern is written down the day it is found (in `learning/patterns.json`) and judged only on trades closed after that day, because any idea looks good on the data it came from.

| Rule | Market | When | Found | Then (inside vs rest) | Since (inside vs rest) | Status |
|---|---|---|---|---|---|---|
| Gap fade (late entry) | US stock | the day before was big | 2026-11-08 | 1.22% (8) vs -0.73% (15) | 0.56% (6) vs 0.55% (13) | Watching |
| Gap fade (late entry) | US stock | the trade was with the longer trend | 2026-11-08 | 0.69% (13) vs -1.01% (10) | 0.03% (8) vs 0.93% (11) | Watching |
| Gap fade (late entry) | US stock | the trade was against the longer trend | 2026-11-08 | -1.01% (10) vs 0.69% (13) | 0.93% (11) vs 0.03% (8) | Watching |
| Gap fade | US stock | the day before was big | 2026-11-08 | 0.95% (10) vs -0.56% (17) | 1.60% (6) vs 0.97% (13) | Watching |
| Breakout | IN index | the market opened in the trade's favour | 2026-11-29 | -0.35% (8) vs 0.23% (34) | - | Watching |
| Extreme-close fade | IN index | the day before was big | 2026-11-29 | 0.96% (9) vs -0.54% (12) | - | Watching |

Rupees and dollars are never added together. Questions: N_H = High breaks, N_L = Low breaks, O_G = Gap fills, O_C = Closes above yesterday's close.
