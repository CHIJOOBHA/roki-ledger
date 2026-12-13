# Roki vs its frozen twin

Updated 2026-12-13. The twin is Roki's brain exactly as first approved (`e63a54e348dd979a`, 2026-10-22); it never learns.
Roki today runs brain `d63856a4b1f8032d` (approved 2026-11-08). Both rebuild the paper record since 2026-10-22 from the same real prices.
If Roki's changes are real learning, Roki should do better than the twin over time. Small samples are mostly luck. Not investment advice.

**Roki has learned since the baseline.** The gap below is what those approved changes did on real prices.

| Rule | Market | Roki trades | Roki won | Roki result | Twin trades | Twin won | Twin result | Difference |
|---|---|---|---|---|---|---|---|---|
| Big-gap fade | US stock | 0 | 0 | - | 1 | 0 | −$25.71 | +$25.71 |
| Breakout | crypto | 0 | 0 | - | 8 | 3 | −$38.5 | +$38.5 |
| Gap fade | US stock | 2 | 0 | −$20.21 | 2 | 0 | −$43.26 | +$23.05 |
| Extreme-close fade | IN index | 1 | 0 | −₹260 | 1 | 0 | −₹306 | +₹46 |
| Extreme-close fade | IN stock | 1 | 1 | +₹1,626 | 1 | 1 | +₹3,253 | −₹1,626 |

Each market stays in its own currency; rupees and dollars are never added together.
