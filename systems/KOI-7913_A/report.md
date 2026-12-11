# KOI-7913 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158320130 | 11 | 30 min, 2 min | 171,417 | 2458683 to 2460559 |
| Kepler | kplr008873450 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## KOI-7913 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-7913 b subtracted; 170,689 points over 1875.84 d, white noise 10010 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.17013 d | 11460 | 3.64 | 9.843 | 6 | alias (one transit deviates (epoch 32, 3.3σ; another planet's transit or a gap's edge?)) |
| 70.05416 d | 12620 | 5.16 | 9.65 | 4 | candidate |
| 92.65943 d | 19170 | 3.4 | 9.638 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 61.89372 d | 17440 | 3.37 | 9.606 | 2 | alias (single event: one transit carries 76% of the SNR²; odd/even depths differ by 3.2σ (12431 and 24387 ppm): an eclipsing binary at 123.7874 d?) |
| 88.295 d | 13990 | 4 | 9.53 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 12, -3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-7913 b subtracted; 64,248 points over 1459.45 d, white noise 390.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.688895 d | 470.5 | 11 | 13.75 | 799 | threshold (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (369 and 580 ppm): an eclipsing binary at 3.3778 d?) |
| 3.377129 d | 576.7 | 12.1 | 12.51 | 404 | threshold (inconsistent depths: χ²/dof 1.6) |
| 6.754524 d | 668 | 8.99 | 8.838 | 202 | alias (one transit deviates (epoch 123, 7.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.490, 95% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 10.14845 d | 627.2 | 14.2 | 8.521 | 134 | alias (one transit deviates (epoch 73, 7.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.669, 100% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 5.066414 d | 576.3 | 8.16 | 8.3 | 261 | alias (inconsistent depths: χ²/dof 1.9; secondary eclipse at phase 0.347, 88% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

