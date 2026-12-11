# K2-45

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38087018 | 3 | 2 min | 46,299 | 2459527 to 2460285 |
| K2 | ktwo201345483 | 1 | 29 min | 3,446 | 2456810 to 2456890 |

## K2-45 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | folded (SNR 30.2) | — | 0.14161 +0.00358 −0.00337 | 88.48 +1.01 −1.39 | 0.236 +0.190 −0.155 | 8.84 +0.35 −0.54 | 1.668 +0.048 −0.044 | 20053 +1027 −943 | ok, 38 windows |
| K2 | 45 | 43 | 1.01 | 0.13818 +0.00321 −0.00208 | 88.07 +1.21 −1.62 | 0.241 +0.178 −0.150 | 7.84 +0.21 −0.45 | 1.722 +0.027 −0.021 | 19095 +897 −572 | ok, 43 windows |

TESS: too shallow to time transit by transit; all 43 transits folded at one period: T0 2459906.62944 ± 0.00126, P 1.7292531 ± 0.00000993 d, 20900 ppm in the fold.

**All missions on one line:** 43 times over 0.2 yr; T0 2456842.382309 ± 0.000126, P 1.72926594 ± 1.0e-5 d; χ²ᵣ 1.657, scatter 1.86 min (median error 1.01 min). No flag.

No period stands out in the O − C.

![O − C of K2-45 b](figures/K2-45_b_oc.svg)

![K2-45 b folded, TESS](figures/K2-45_b_tess_fold.svg)

![K2-45 b folded, K2](figures/K2-45_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-45 b subtracted; 46,137 points over 758.934 d, white noise 24540 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.66418 d | 9622 | 2.23 | 6.405 | 5 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 35, 3.7σ; another planet's transit or a gap's edge?)) |
| 13.6973 d | 27440 | 0.333 | 6.357 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 26.7681 d | 14270 | 1.61 | 6.1 | 3 | candidate |
| 7.410463 d | 6874 | 2.34 | 5.875 | 8 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 102, 4.5σ; another planet's transit or a gap's edge?)) |
| 3.701985 d | 4457 | 2.28 | 5.713 | 18 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 204, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-45 b subtracted; 3,394 points over 79.9292 d, white noise 731.1 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 8.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.45027 d | 20560 | 0.656 | 33.79 | 0 | alias (0 transits with data) |
| 24.55132 d | 18970 | 0.806 | 33.7 | 0 | residue (0 transits with data) |
| 31.4055 d | 62510 | 0.517 | 33.7 | 0 | alias (0 transits with data) |
| 17.91012 d | 20380 | 0.665 | 33.68 | 0 | alias (0 transits with data) |
| 17.1907 d | 16080 | 0.655 | 30.02 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

