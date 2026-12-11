# K2-57

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 146799150 | 4 | 2 min | 63,050 | 2458354 to 2460829 |
| K2 | ktwo206026136 | 1 | 29 min | 3,034 | 2456978 to 2457046 |

## K2-57 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 5 | 7.95 | 0.03395 +0.00148 −0.00153 | 88.67 +0.24 −0.21 | 0.576 +0.077 −0.096 | 24.19 +0.95 −0.88 | 2.583 +0.142 −0.141 | 1153 +102 −101 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.1 yr; T0 2456993.337849 ± 0.002340, P 9.00382319 ± 1.9e-3 d; χ²ᵣ 1.229, scatter 8.477 min (median error 7.95 min). No flag.

![O − C of K2-57 b](figures/K2-57_b_oc.svg)

![K2-57 b folded, K2](figures/K2-57_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-57 b subtracted; 62,807 points over 2474.41 d, white noise 8710 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.03015 d | 5089 | 2.25 | 6.635 | 3 | candidate |
| 31.30689 d | 7226 | 0.969 | 6.494 | 3 | candidate |
| 27.23868 d | 4188 | 2.06 | 6.457 | 4 | candidate |
| 3.983969 d | 4305 | 0.344 | 6.233 | 21 | candidate |
| 24.16096 d | 4195 | 1.05 | 5.712 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-57 b subtracted; 2,958 points over 68.3239 d, white noise 288.4 ppm; periods 0.5 to 34.162 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.09806 d | 1473 | 4.05 | 16.26 | 4 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 51.4; odd/even depths differ by 11.0σ; odd/even depths differ by 11.4σ (282 and 2362 ppm): an eclipsing binary at 40.1961 d?) |
| 10.05723 d | 911.6 | 3.95 | 13.8 | 7 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 40.7; odd/even depths differ by 8.8σ; odd/even depths differ by 8.6σ (266 and 1432 ppm): an eclipsing binary at 20.1145 d?) |
| 22.32276 d | 1458 | 3.28 | 13.32 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.3σ; odd/even depths differ by 11.1σ (3133 and 574 ppm): an eclipsing binary at 44.6455 d?) |
| 7.657845 d | 559.3 | 3.93 | 9.957 | 9 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, 14.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.2σ (1118 and 181 ppm): an eclipsing binary at 15.3157 d?) |
| 30.14184 d | 1353 | 3.3 | 9.864 | 2 | candidate (single event: one transit carries 80% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

