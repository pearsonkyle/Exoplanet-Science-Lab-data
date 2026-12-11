# KELT-6

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 165987272 | 2 | 2 min | 26,568 | 2458930 to 2459664 |

## KELT-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.01 | 0.07610 +0.00078 −0.00074 | 87.56 +1.44 −1.25 | 0.287 +0.127 −0.166 | 8.65 +0.29 −0.41 | 5.786 +0.043 −0.036 | 5791 +120 −111 | ok, 4 windows |

**All missions on one line:** 4 times over 2.0 yr; T0 2459321.281220 ± 0.000622, P 7.84560409 ± 1.4e-5 d; χ²ᵣ 3.212, scatter 1.292 min (median error 1.01 min). No flag.

![O − C of KELT-6 b](figures/KELT-6_b_oc.svg)

![KELT-6 b folded, TESS](figures/KELT-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-6 b subtracted; 26,472 points over 733.832 d, white noise 957.1 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.539918 d | 451.4 | 0.312 | 5.742 | 23 | candidate |
| 2.84711 d | 504.6 | 0.414 | 5.48 | 13 | candidate |
| 5.477059 d | 373.6 | 1.03 | 5.154 | 8 | candidate |
| 0.9185444 d | 198.3 | 0.704 | 5.006 | 40 | candidate |
| 2.498018 d | 250.6 | 1.08 | 4.991 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

