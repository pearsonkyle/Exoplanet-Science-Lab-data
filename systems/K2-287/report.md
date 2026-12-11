# K2-287

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo249451861 | 1 | 29 min | 3,932 | 2457989 to 2458077 |

## K2-287 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 5 | 0.277 | 0.07903 +0.00044 −0.00037 | 88.16 +0.07 −0.08 | 0.552 +0.016 −0.016 | 24.15 +0.26 −0.28 | 3.543 +0.012 −0.012 | 6246 +69 −59 | ok, 5 windows |

**All missions on one line:** 5 times over 0.2 yr; T0 2458031.508803 ± 0.000090, P 14.89320724 ± 4.6e-5 d; χ²ᵣ 0.3617, scatter 0.1432 min (median error 0.277 min). No flag.

![O − C of K2-287 b](figures/K2-287_b_oc.svg)

![K2-287 b folded, K2](figures/K2-287_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-287 b subtracted; 3,873 points over 87.8365 d, white noise 53.26 ppm; periods 0.5 to 43.918 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.89419 d | 1141 | 0.758 | 35.64 | 0 | residue (0 transits with data) |
| 7.447681 d | 1339 | 0.246 | 35.4 | 0 | residue (0 transits with data) |
| 3.723808 d | 1193 | 0.149 | 35 | 0 | residue (0 transits with data) |
| 2.978999 d | 1151 | 0.138 | 34.78 | 0 | residue (0 transits with data) |
| 2.127814 d | 1121 | 0.124 | 34.55 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

