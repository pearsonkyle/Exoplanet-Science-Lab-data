# K2-380

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 90605642 | 1 | 2 min | 14,769 | 2460803 to 2460828 |
| K2 | ktwo214419545 | 1 | 29 min | 3,092 | 2457302 to 2457383 |

## K2-380 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 6 | 14.7 | 0.02104 +0.00169 −0.00150 | 86.37 +0.50 −0.63 | 0.922 +0.024 −0.030 | 14.55 +1.84 −1.86 | 2.184 +0.166 −0.152 | 443 +74 −61 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457340.541311 ± 0.010200, P 9.40963391 ± 6.9e-3 d; χ²ᵣ 15.61, scatter 46.49 min (median error 14.7 min). Flags: excess scatter.

![O − C of K2-380 b](figures/K2-380_b_oc.svg)

![K2-380 b folded, K2](figures/K2-380_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-380 b subtracted; 14,698 points over 25.0683 d, white noise 1809 ppm; periods 0.5 to 12.534 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.676525 d | 2733 | 0.394 | 6.316 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.134715 d | 1150 | 0.217 | 5.859 | 17 | candidate |
| 2.267257 d | 875 | 0.573 | 5.272 | 9 | candidate |
| 7.069237 d | 1811 | 0.791 | 5.267 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 2.480963 d | 811.7 | 0.607 | 5.035 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-380 b subtracted; 2,896 points over 80.9506 d, white noise 100.2 ppm; periods 0.5 to 40.475 d; the periodogram's noise floor is SNR 24.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.90969 d | 12710 | 1.8 | 107.3 | 1 | residue (1 transit with data) |
| 25.07705 d | 13110 | 1.91 | 104.5 | 1 | residue (1 transit with data) |
| 26.04615 d | 12160 | 2.3 | 103.9 | 1 | residue (1 transit with data) |
| 26.92057 d | 13190 | 1.63 | 103.5 | 1 | residue (1 transit with data) |
| 35.66226 d | 11450 | 2.33 | 102.9 | 1 | residue (1 transit with data; odd/even depths differ by 62.0σ (447 and 11994 ppm): an eclipsing binary at 71.3245 d?) |

![Periodogram, K2](figures/residual_k2.svg)
