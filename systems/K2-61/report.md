# K2-61

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 402314147 | 2 | 2 min | 25,665 | 2459448 to 2460829 |
| K2 | ktwo206044803 | 1 | 29 min | 3,106 | 2456977 to 2457046 |

## K2-61 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| K2 | 27 | folded (SNR 21.1) | — | 0.01656 +0.00063 −0.00063 | 88.74 +0.85 −1.11 | 0.169 +0.143 −0.114 | 7.66 +0.27 −0.23 | 2.563 +0.080 −0.106 | 274 +21 −20 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 27 transits folded at one period: T0 2457011.52392 ± 0.00224, P 2.5733865 ± 0.000289 d, 309 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-61 b folded, K2](figures/K2-61_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-61 b subtracted; 25,548 points over 1380.82 d, white noise 4067 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5878743 d | 720.4 | 0.916 | 6.258 | 60 | candidate |
| 0.8178123 d | 1461 | 0.301 | 6.162 | 43 | candidate |
| 1.175788 d | 601.2 | 2.1 | 5.707 | 31 | candidate |
| 3.010762 d | 934.6 | 2.07 | 5.705 | 13 | candidate |
| 0.9618717 d | 1148 | 0.495 | 5.588 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-61 b subtracted; 3,059 points over 69.0798 d, white noise 104.7 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.62517 d | 2108 | 0.425 | 17.93 | 0 |  (0 transits with data) |
| 9.378588 d | 4214 | 0.402 | 15.7 | 0 |  (0 transits with data) |
| 3.922705 d | 32510 | 0.72 | 15.5 | 0 | residue (0 transits with data) |
| 33.69069 d | 737.6 | 3.63 | 15.46 | 2 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (859 and 327 ppm): an eclipsing binary at 67.3814 d?) |
| 18.46537 d | 359.3 | 4.82 | 14.81 | 4 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 51.9; odd/even depths differ by 11.1σ; odd/even depths differ by 11.4σ (102 and 657 ppm): an eclipsing binary at 36.9307 d?) |

![Periodogram, K2](figures/residual_k2.svg)

