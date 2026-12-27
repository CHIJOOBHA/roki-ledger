# Roki vs its frozen twin

Updated 2026-12-27. The twin is Roki's brain exactly as first approved (`e63a54e348dd979a`, 2026-10-22); it never learns.
Roki today runs brain `d63856a4b1f8032d` (approved 2026-11-08). Both rebuild the paper record since 2026-10-22 from the same real prices.
If Roki's changes are real learning, Roki should do better than the twin over time. Small samples are mostly luck. Not investment advice.

**Roki has learned since the baseline.** The gap below is what those approved changes did on real prices.

| Rule | Market | Roki trades | Roki won | Roki result | Twin trades | Twin won | Twin result | Difference |
|---|---|---|---|---|---|---|---|---|
| Big-gap fade | US stock | 0 | 0 | - | 1 | 0 | −$0.2 | +$0.2 |
| Breakout | crypto | 0 | 0 | - | 10 | 2 | −$63.08 | +$63.08 |
| Gap fade | US stock | 0 | 0 | - | 1 | 0 | −$0.2 | +$0.2 |
| Extreme-close fade | IN index | 3 | 1 | −₹347 | 3 | 1 | −₹667 | +₹320 |
| Extreme-close fade | IN stock | 1 | 0 | −₹378 | 2 | 0 | −₹1,200 | +₹822 |

Each market stays in its own currency; rupees and dollars are never added together.
