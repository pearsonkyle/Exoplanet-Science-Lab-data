# CoRoT-5

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234112540 | 3 | 2 min | 46,467 | 2458468 to 2460689 |

## CoRoT-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 6.23 | 0.12272 +0.00312 −0.00280 | 85.13 +0.26 −0.26 | 0.814 +0.020 −0.023 | 8.99 +0.29 −0.29 | 2.858 +0.067 −0.069 | 15059 +775 −678 | ok, 16 windows |

**All missions on one line:** 16 times over 6.1 yr; T0 2459544.505847 ± 0.001100, P 4.03792386 ± 5.1e-6 d; χ²ᵣ 0.941, scatter 6.088 min (median error 6.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 407.6 ± 555 ms/yr (ΔBIC 2.233).

![O − C of CoRoT-5 b](figures/CoRoT-5_b_oc.svg)

![CoRoT-5 b folded, TESS](figures/CoRoT-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-5 b subtracted; 46,288 points over 2220.61 d, white noise 10500 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.99955 d | 8180 | 2.43 | 6.933 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 42.30722 d | 8170 | 2.43 | 6.932 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 37.93061 d | 8170 | 2.43 | 6.932 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 24.17555 d | 5131 | 2.48 | 6.836 | 4 | candidate |
| 20.18954 d | 5981 | 1.27 | 5.956 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

