# HAT-P-15

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 353459965 | 2 | 2 min | 26,304 | 2459913 to 2460663 |

## HAT-P-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.28 | 0.09822 +0.00135 −0.00121 | 89.27 +0.39 −0.35 | 0.293 +0.122 −0.154 | 19.32 +0.63 −0.87 | 5.502 +0.049 −0.045 | 9647 +268 −236 | ok, 4 windows |

**All missions on one line:** 4 times over 2.0 yr; T0 2460244.102422 ± 0.000650, P 10.86345316 ± 2.0e-5 d; χ²ᵣ 1.985, scatter 1.36 min (median error 1.28 min). No flag.

![O − C of HAT-P-15 b](figures/HAT-P-15_b_oc.svg)

![HAT-P-15 b folded, TESS](figures/HAT-P-15_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-15 b subtracted; 26,119 points over 750.282 d, white noise 1861 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.744863 d | 1058 | 2.28 | 7.077 | 4 | unstable |
| 3.340283 d | 484 | 3.16 | 6.546 | 13 | candidate |
| 6.649379 d | 684.8 | 3.62 | 6.542 | 6 | alias |
| 15.77514 d | 1117 | 2.45 | 6.452 | 3 | unstable |
| 8.594977 d | 1042 | 1.71 | 6.251 | 4 | unstable (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

