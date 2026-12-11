# KELT-21

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 203189770 | 7 | 30 min, 2 min | 82,821 | 2458683 to 2460559 |

## KELT-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 42 | 0.819 | 0.09950 +0.00033 −0.00037 | 86.67 +0.27 −0.27 | 0.401 +0.027 −0.028 | 6.90 +0.08 −0.08 | 4.114 +0.011 −0.012 | 9901 +65 −73 | ok, 42 windows |

**All missions on one line:** 42 times over 5.1 yr; T0 2459958.545328 ± 0.000103, P 3.61277129 ± 6.1e-7 d; χ²ᵣ 1.158, scatter 1.19 min (median error 0.819 min). No flag.

No period stands out in the O − C.

Period change (not significant): 0.8295 ± 73.5 ms/yr (ΔBIC 3.738).

![O − C of KELT-21 b](figures/KELT-21_b_oc.svg)

![KELT-21 b folded, TESS](figures/KELT-21_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-21 b subtracted; 82,400 points over 1875.82 d, white noise 1322 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.86298 d | 902.5 | 5.74 | 8.959 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 95.01604 d | 940.5 | 5.23 | 8.83 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 82.06033 d | 1005 | 4.49 | 8.618 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 75.22197 d | 1005 | 4.49 | 8.618 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 69.43567 d | 1005 | 4.49 | 8.618 | 2 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

