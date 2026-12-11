# K2-184

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21244210 | 5 | 2 min, 3 min | 64,126 | 2459500 to 2461062 |
| K2 | ktwo211594205 | 2 | 29 min, 59 s | 76,630 | 2457140 to 2458302 |

## K2-184 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 3.44 | 0.01792 +0.00027 −0.00028 | 89.69 +0.22 −0.31 | 0.063 +0.063 −0.044 | 27.10 +0.51 −0.43 | 2.527 +0.043 −0.045 | 321 +10 −10 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.1 yr; T0 2457844.617638 ± 0.009800, P 16.97807042 ± 3.1e-4 d; χ²ᵣ 113.9, scatter 32.8 min (median error 3.44 min). Flags: excess scatter.

![O − C of K2-184 b](figures/K2-184_b_oc.svg)

![K2-184 b folded, K2](figures/K2-184_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-184 b subtracted; 63,879 points over 1561.87 d, white noise 822.1 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 7.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.39692 d | 826 | 1.66 | 7.799 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 49.01648 d | 825.8 | 1.66 | 7.798 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 58.44272 d | 823.6 | 1.66 | 7.782 | 2 | untested (single event: one transit carries 78% of the SNR²) |
| 54.26824 d | 823.6 | 1.66 | 7.782 | 2 | untested (single event: one transit carries 78% of the SNR²) |
| 50.65036 d | 823.6 | 1.66 | 7.782 | 2 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-184 b subtracted; 76,392 points over 1162.73 d, white noise 90.61 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.24375 d | 142.1 | 1.63 | 7.228 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 13.50303 d | 71.58 | 1.42 | 6.783 | 6 | candidate |
| 96.00665 d | 119.3 | 2.29 | 6.682 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 15.09438 d | 81 | 0.934 | 6.152 | 3 | unstable |
| 11.53515 d | 61.78 | 0.93 | 6.097 | 5 | alias |

![Periodogram, K2](figures/residual_k2.svg)

