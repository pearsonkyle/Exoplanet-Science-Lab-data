# K2-319

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301540319 | 3 | 2 min | 46,715 | 2459527 to 2460286 |
| K2 | ktwo201663879 | 1 | 29 min | 3,340 | 2457906 to 2457985 |

## K2-319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 10.8 | 0.02826 +0.00095 −0.00099 | 89.85 +0.10 −0.16 | 0.106 +0.109 −0.073 | 40.37 +0.86 −0.97 | 5.139 +0.131 −0.125 | 799 +55 −55 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457942.255261 ± 0.006350, P 26.68134635 ± 6.5e-3 d; χ²ᵣ 2.243, scatter 26.26 min (median error 10.8 min). No flag.

![O − C of K2-319 b](figures/K2-319_b_oc.svg)

![K2-319 b folded, K2](figures/K2-319_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-319 b subtracted; 46,552 points over 758.934 d, white noise 2428 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.72487 d | 1520 | 1.52 | 6.724 | 4 | candidate |
| 20.23603 d | 819.1 | 3.01 | 6.23 | 5 | candidate |
| 10.11801 d | 721.2 | 3 | 6.032 | 7 | alias |
| 0.5855914 d | 547.1 | 0.276 | 5.8 | 111 | candidate |
| 8.850101 d | 783.8 | 1.86 | 5.774 | 8 | alias (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-319 b subtracted; 3,232 points over 79.092 d, white noise 139.6 ppm; periods 0.5 to 39.546 d; the periodogram's noise floor is SNR 16.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.10018 d | 19280 | 0.723 | 76.42 | 0 | residue (0 transits with data) |
| 30.17798 d | 18630 | 1 | 76.38 | 0 | residue (0 transits with data) |
| 22.76446 d | 17760 | 0.892 | 76.25 | 0 | residue (0 transits with data) |
| 32.0828 d | 22340 | 0.594 | 75.71 | 0 | residue (0 transits with data) |
| 24.73535 d | 16700 | 0.844 | 75.51 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

