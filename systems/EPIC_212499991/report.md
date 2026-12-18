# EPIC 212499991

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212499991 | 2 | 29 min | 6,131 | 2457217 to 2458247 |

## EPIC 212499991 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** EPIC 212499991 b subtracted; 5,935 points over 1029.02 d, white noise 159.8 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.84009 d | 1334 | 3.31 | 17.76 | 2 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 11, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.3σ (1919 and 1063 ppm): an eclipsing binary at 171.6802 d?) |
| 62.9494 d | 1333 | 3.31 | 17.75 | 2 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 15, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.3σ (1919 and 1064 ppm): an eclipsing binary at 125.8988 d?) |
| 72.63479 d | 1616 | 2.18 | 17.31 | 2 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 13, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 5.6σ (2476 and 1302 ppm): an eclipsing binary at 145.2696 d?) |
| 78.68809 d | 1682 | 2 | 17.24 | 2 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 12, 2.7σ; another planet's transit or a gap's edge?)) |
| 67.44694 d | 1682 | 2 | 17.24 | 2 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 14, 2.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

