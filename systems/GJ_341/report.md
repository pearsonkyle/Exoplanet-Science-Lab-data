# GJ 341

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 359271092 | 7 | 2 min | 119,066 | 2458544 to 2460747 |

## GJ 341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 19.9) | — | 0.01581 +0.00041 −0.00045 | 89.29 +0.39 −0.29 | 0.315 +0.113 −0.167 | 25.34 +0.92 −1.00 | 2.195 +0.060 −0.042 | 250 +13 −14 | ok, 23 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2459642.73115 ± 0.00198, P 7.5768700 ± 0.0000236 d, 233 ppm in the fold.

**Timing:** no transit could be timed one by one.

![GJ 341 b folded, TESS](figures/GJ_341_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 341 b subtracted; 118,564 points over 2202.79 d, white noise 367.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Listed: 2.426607 d (77.84 ppm, SNR 8.886, 69 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.426607 d | 77.84 | 1.32 | 8.886 | 69 | threshold |
| 87.8275 d | 369.6 | 1.4 | 7.387 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.853211 d | 82.67 | 1.33 | 6.72 | 35 | alias |
| 24.09826 d | 144.5 | 1.45 | 5.838 | 8 | candidate (one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 16.15984 d | 78.03 | 2.97 | 5.314 | 11 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

