# K2-291

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27039476 | 2 | 2 min | 31,627 | 2459474 to 2460259 |
| K2 | ktwo247418783 | 1 | 29 min | 3,530 | 2457821 to 2457901 |

## K2-291 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 8.96) | — | 0.01652 +0.00118 −0.00112 | 86.50 +1.32 −0.97 | 0.480 +0.115 −0.173 | 7.86 +0.32 −0.30 | 1.942 +0.128 −0.130 | 273 +40 −36 | ok, 20 windows |
| K2 | 35 | 32 | 6.15 | 0.01640 +0.00034 −0.00046 | 85.84 +0.63 −0.55 | 0.570 +0.053 −0.071 | 7.83 +0.33 −0.31 | 1.837 +0.055 −0.052 | 269 +11 −15 | ok, 32 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459866.08104 ± 0.00215, P 2.2251829 ± 0.0000211 d, 285 ppm in the fold.

**All missions on one line:** 32 times over 0.2 yr; T0 2457858.989179 ± 0.001100, P 2.22504402 ± 9.7e-5 d; χ²ᵣ 2.588, scatter 17.92 min (median error 6.15 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-291 b](figures/K2-291_b_oc.svg)

![K2-291 b folded, TESS](figures/K2-291_b_tess_fold.svg)

![K2-291 b folded, K2](figures/K2-291_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-291 b subtracted; 31,510 points over 785.178 d, white noise 760.2 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.224917 d | 225.9 | 1.79 | 5.59 | 12 | candidate |
| 2.588811 d | 328.9 | 0.529 | 5.323 | 16 | candidate |
| 1.546952 d | 123.9 | 2.29 | 5.202 | 28 | alias |
| 0.8791414 d | 172.2 | 0.584 | 5.125 | 49 | candidate |
| 1.316368 d | 95.46 | 3.07 | 5.037 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-291 b subtracted; 3,473 points over 80.4808 d, white noise 41.12 ppm; periods 0.5 to 40.24 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.31879 d | 319.3 | 5.21 | 9.535 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 5.683867 d | 93.59 | 4.69 | 8.888 | 14 | candidate (inconsistent depths: χ²/dof 10.8) |
| 9.911615 d | 117.4 | 6.1 | 8.623 | 8 | residue (one transit deviates (epoch 1, -3.6σ; another planet's transit or a gap's edge?)) |
| 2.523923 d | 55.75 | 3.88 | 7.567 | 30 | candidate (inconsistent depths: χ²/dof 4.8) |
| 4.525678 d | 65.5 | 4.35 | 6.886 | 18 | alias (inconsistent depths: χ²/dof 7.6; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (37 and 99 ppm): an eclipsing binary at 9.0514 d?) |

![Periodogram, K2](figures/residual_k2.svg)
