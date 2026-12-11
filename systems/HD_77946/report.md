# HD 77946

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 39699648 | 2 | 2 min | 33,955 | 2458870 to 2459607 |

## HD 77946 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 6.37 | 0.02125 +0.00066 −0.00064 | 86.40 +0.20 −0.19 | 0.688 +0.030 −0.032 | 11.86 +0.20 −0.21 | 3.011 +0.085 −0.101 | 452 +28 −27 | ok, 6 windows |

**All missions on one line:** 6 times over 2.0 yr; T0 2459130.565958 ± 0.002710, P 6.52735683 ± 5.3e-5 d; χ²ᵣ 2.481, scatter 11.63 min (median error 6.37 min). No flag.

![O − C of HD 77946 b](figures/HD_77946_b_oc.svg)

![HD 77946 b folded, TESS](figures/HD_77946_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 77946 b subtracted; 33,829 points over 736.462 d, white noise 493.1 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.155979 d | 126.8 | 1.79 | 5.582 | 13 | candidate |
| 1.819355 d | 100.6 | 1.39 | 5.41 | 26 | candidate |
| 2.593681 d | 168.5 | 0.715 | 5.323 | 18 | alias |
| 3.822327 d | 127.8 | 1.65 | 5.165 | 13 | candidate |
| 1.408446 d | 100.1 | 0.918 | 4.859 | 33 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

