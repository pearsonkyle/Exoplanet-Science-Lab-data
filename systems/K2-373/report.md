# K2-373

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27626711 | 8 | 30 min, 2 min, 3 min | 95,430 | 2458492 to 2461063 |
| K2 | ktwo211539054 | 2 | 29 min | 5,556 | 2457140 to 2458302 |

## K2-373 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| K2 | 11 | 9 | 14.5 | 0.01448 +0.00071 −0.00064 | 87.67 +0.77 −0.85 | 0.629 +0.116 −0.157 | 15.51 +1.91 −2.13 | 4.337 +0.181 −0.174 | 210 +21 −18 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.1 yr; T0 2457535.966447 ± 0.017700, P 11.01926779 ± 3.8e-4 d; χ²ᵣ 27.5, scatter 114.9 min (median error 14.5 min). Flags: excess scatter.

Period change (not significant): -380400 ± 683000 ms/yr (ΔBIC -6.342).

![O − C of K2-373 b](figures/K2-373_b_oc.svg)

![K2-373 b folded, K2](figures/K2-373_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-373 b subtracted; 95,068 points over 2571.28 d, white noise 1025 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.98323 d | 698.9 | 2.37 | 8.669 | 3 | candidate |
| 63.47198 d | 1100 | 1.3 | 8.595 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 93.15576 d | 1074 | 1.41 | 8.309 | 2 | untested (single event: one transit carries 86% of the SNR²) |
| 82.13294 d | 607.2 | 2.37 | 8.033 | 4 | candidate |
| 55.60292 d | 671.9 | 3.05 | 7.64 | 2 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-373 b subtracted; 5,405 points over 1162.71 d, white noise 60.78 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.67338 d | 2122 | 2.73 | 40.45 | 1 | threshold (1 transit with data) |
| 63.86239 d | 1658 | 3.8 | 39.19 | 1 |  (1 transit with data; odd/even depths differ by 17.4σ (1816 and 639 ppm): an eclipsing binary at 127.7248 d?; odd/even transits offset by 125.3 min (41.9σ): an eccentric eclipsing binary at 127.7248 d?) |
| 67.85376 d | 1643 | 3.88 | 39.05 | 1 |  (1 transit with data) |
| 72.37744 d | 1645 | 3.89 | 38.93 | 1 |  (1 transit with data; odd/even depths differ by 17.4σ (1815 and 636 ppm): an eclipsing binary at 144.7549 d?; odd/even transits offset by 116.2 min (46.6σ): an eccentric eclipsing binary at 144.7549 d?) |
| 27.06067 d | 710.4 | 4.46 | 31.45 | 5 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 224.5; odd/even depths differ by 18.3σ; odd/even depths differ by 19.3σ (1272 and 381 ppm): an eclipsing binary at 54.1213 d?; odd/even transits offset by -42.8 min (8.6σ): an eccentric eclipsing binary at 54.1213 d?) |

![Periodogram, K2](figures/residual_k2.svg)

