# HAT-P-51

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 61205803 | 3 | 30 min, 2 min | 33,889 | 2458765 to 2460610 |

## HAT-P-51 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 16 | 1.91 | 0.12622 +0.00155 −0.00132 | 89.09 +0.55 −0.49 | 0.173 +0.089 −0.104 | 10.94 +0.15 −0.17 | 3.278 +0.030 −0.026 | 15933 +394 −332 | ok, 16 windows |

**All missions on one line:** 16 times over 5.0 yr; T0 2460007.213159 ± 0.000474, P 4.21801829 ± 3.4e-6 d; χ²ᵣ 1.722, scatter 4.755 min (median error 1.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): -123.7 ± 327 ms/yr (ΔBIC 2.526).

![O − C of HAT-P-51 b](figures/HAT-P-51_b_oc.svg)

![HAT-P-51 b folded, TESS](figures/HAT-P-51_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-51 b subtracted; 33,713 points over 1845.6 d, white noise 5187 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 57.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.77224 d | 172600 | 0.272 | 114.7 | 1 | threshold (1 transit with data) |
| 32.315 d | 170600 | 0.272 | 114 | 1 | threshold (1 transit with data) |
| 29.62212 d | 170400 | 0.272 | 113.8 | 1 | threshold (1 transit with data) |
| 38.08557 d | 170100 | 0.272 | 113.6 | 1 | threshold (1 transit with data) |
| 34.39984 d | 169200 | 0.272 | 113.6 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

