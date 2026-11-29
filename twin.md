# Roki vs its frozen twin

Updated 2026-11-29. The twin is Roki's brain exactly as first approved (`e63a54e348dd979a`, 2026-10-22); it never learns.
Roki today runs brain `d63856a4b1f8032d` (approved 2026-11-08). Both rebuild the paper record since 2026-10-22 from the same real prices.
If Roki's changes are real learning, Roki should do better than the twin over time. Small samples are mostly luck. Not investment advice.

**Roki has learned since the baseline.** The gap below is what those approved changes did on real prices.

| Rule | Market | Roki trades | Roki won | Roki result | Twin trades | Twin won | Twin result | Difference |
|---|---|---|---|---|---|---|---|---|
| Big-gap fade | US stock | 1 | 1 | +$9.1 | 3 | 3 | +$61.22 | −$52.12 |
| Breakout | crypto | 0 | 0 | - | 11 | 1 | −$147.59 | +$147.59 |
| Gap fade | US stock | 5 | 3 | +$11.98 | 7 | 5 | +$70.32 | −$58.34 |
| Extreme-close fade | IN index | 3 | 3 | +₹1,063 | 3 | 3 | +₹1,448 | −₹385 |
| Extreme-close fade | IN stock | 3 | 3 | +₹1,719 | 3 | 3 | +₹3,589 | −₹1,870 |

Each market stays in its own currency; rupees and dollars are never added together.
