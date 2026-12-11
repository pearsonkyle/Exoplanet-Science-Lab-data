# K2-274

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 195193560 | 5 | 2 min, 3 min | 63,706 | 2459500 to 2461063 |
| K2 | ktwo212008766 | 2 | 29 min | 5,494 | 2457140 to 2458302 |

## K2-274 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 4.35 | 0.02804 +0.00046 −0.00051 | 89.85 +0.11 −0.15 | 0.084 +0.081 −0.061 | 32.04 +0.39 −0.40 | 3.444 +0.046 −0.048 | 786 +26 −28 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.1 yr; T0 2457653.903117 ± 0.001230, P 14.13301352 ± 3.2e-5 d; χ²ᵣ 1.088, scatter 5.869 min (median error 4.35 min). No flag.

![O − C of K2-274 b](figures/K2-274_b_oc.svg)

![K2-274 b folded, K2](figures/K2-274_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-274 b subtracted; 63,474 points over 1562.11 d, white noise 4069 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.84023 d | 2009 | 1.62 | 5.829 | 4 | candidate |
| 25.73659 d | 2191 | 1.2 | 5.513 | 4 | candidate |
| 7.093728 d | 869.5 | 2.08 | 5.088 | 13 | alias |
| 3.833937 d | 698 | 1.56 | 5.061 | 27 | candidate |
| 12.80199 d | 1126 | 2.33 | 5.033 | 7 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-274 b subtracted; 5,357 points over 1162.34 d, white noise 121.7 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 9.75. Listed: 73.70999 d (1710 ppm, SNR 41.72, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.10312 d | 1712 | 3.72 | 41.72 | 2 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 16, -8.9σ; another planet's transit or a gap's edge?)) |
| 73.70999 d | 1710 | 3.72 | 41.72 | 2 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 15, -8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.2σ; odd/even depths differ by 11.6σ (1231 and 2196 ppm): an eclipsing binary at 147.4200 d?; odd/even transits offset by 19.7 min (12.0σ): an eccentric eclipsing binary at 147.4200 d?) |
| 25.71308 d | 1579 | 2.95 | 38.14 | 3 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 189.8; odd/even depths differ by 17.2σ; odd/even depths differ by 17.7σ (2435 and 941 ppm): an eclipsing binary at 51.4262 d?) |
| 29.83588 d | 1012 | 3.35 | 32.96 | 4 | candidate (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 333.3; odd/even depths differ by 25.4σ; odd/even depths differ by 25.4σ (2305 and 545 ppm): an eclipsing binary at 59.6718 d?; secondary eclipse at phase 0.060, 47% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 30.65483 d | 1669 | 2.34 | 30.26 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 37, -16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.9σ (1687 and 294 ppm): an eclipsing binary at 61.3097 d?; secondary eclipse at phase 0.025, 38% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, K2](figures/residual_k2.svg)

