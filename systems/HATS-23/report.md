# HATS-23

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 7088246 | 4 | 2 min | 62,094 | 2458657 to 2461205 |

## HATS-23 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 33 | 4.66 | 0.17678 +0.10969 −0.03971 | 80.52 +1.15 −1.68 | 0.974 +0.140 −0.069 | 5.94 +0.34 −0.22 | 1.860 +0.054 −0.052 | 31251 +50811 −12464 | ok, 33 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 33 times over 7.0 yr; T0 2460322.259592 ± 0.000571, P 2.16050831 ± 1.3e-6 d; χ²ᵣ 0.6006, scatter 3.726 min (median error 4.66 min). No flag.

No period stands out in the O − C.

Period change (not significant): 59.83 ± 125 ms/yr (ΔBIC 3.269).

![O − C of HATS-23 b](figures/HATS-23_b_oc.svg)

![HATS-23 b folded, TESS](figures/HATS-23_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-23 b subtracted; 61,807 points over 2547.24 d, white noise 9045 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 5.99. Listed: 23.89888 d (6765 ppm, SNR 10.71, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.89888 d | 6765 | 2.82 | 10.71 | 4 | candidate (one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 43.49711 d | 6009 | 4.68 | 9.089 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 53.04525 d | 6006 | 4.68 | 9.087 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 11.9494 d | 3421 | 2.61 | 7.68 | 8 | alias (inconsistent depths: χ²/dof 9.7; odd/even depths differ by 6.7σ; odd/even depths differ by 7.1σ (639 and 7064 ppm): an eclipsing binary at 23.8988 d?) |
| 7.961655 d | 2390 | 2.79 | 7 | 12 | alias (inconsistent depths: χ²/dof 8.1) |

![Periodogram, TESS](figures/residual_tess.svg)

