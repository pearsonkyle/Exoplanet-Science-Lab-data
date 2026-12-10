# EPIC 220674823

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo220674823 | 1 | 29 min | 3,232 | 2457392 to 2457471 |

## EPIC 220674823 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 122 | folded (SNR 19.5) | — | — | — | — | — | — | — | no windows, 0 windows |

K2: too shallow to time transit by transit; all 137 transits folded at one period: T0 2457431.71913 ± 0.000899, P 0.5712697 ± 0.0000228 d, 293 ppm in the fold.

**Timing:** no transit could be timed one by one.

## EPIC 220674823 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 4 | 11.4 | 0.02644 +0.00091 −0.00108 | 88.68 +0.21 −0.17 | 0.514 +0.061 −0.079 | 23.21 +0.36 −0.36 | 3.805 +0.173 −0.137 | 699 +49 −56 | ok, 4 windows |

**All missions on one line:** 4 times over 0.1 yr; T0 2457445.748023 ± 0.002600, P 13.34096749 ± 2.3e-3 d; χ²ᵣ 0.2511, scatter 5.337 min (median error 11.4 min). No flag.

![O − C of EPIC 220674823 c](figures/EPIC_220674823_c_oc.svg)

![EPIC 220674823 c folded, K2](figures/EPIC_220674823_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** EPIC 220674823 b, EPIC 220674823 c subtracted; 3,103 points over 77.7427 d, white noise 118.5 ppm; periods 0.5 to 37.821 d; the periodogram's noise floor is SNR 4.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.60855 d | 2113 | 1.27 | 18.42 | 1 |  (1 transit with data) |
| 7.842621 d | 2734 | 0.221 | 17.44 | 0 |  (0 transits with data) |
| 28.79113 d | 1679 | 0.642 | 15.49 | 0 |  (0 transits with data) |
| 21.17731 d | 3806 | 1.07 | 15.07 | 0 | residue (0 transits with data) |
| 9.59532 d | 1536 | 0.343 | 14.88 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

