# Kepler-734

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272845785 | 4 | 2 min | 70,699 | 2460313 to 2460559 |
| Kepler | kplr009479273 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-734 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 5.21) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | 175 | 3.61 | 0.04333 +0.00052 −0.00043 | 86.08 +0.43 −0.49 | 0.582 +0.047 −0.045 | 8.53 +0.31 −0.35 | 4.752 +0.028 −0.029 | 1877 +46 −37 | ok, 175 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.21; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 175 times over 4.0 yr; T0 2455625.268096 ± 0.000201, P 6.10484876 ± 2.9e-6 d; χ²ᵣ 1.112, scatter 4.01 min (median error 3.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): 539.4 ± 495 ms/yr (ΔBIC 3.841).

![O − C of Kepler-734 b](figures/Kepler-734_b_oc.svg)

**Velocities:** no velocities.

![Kepler-734 b folded, Kepler](figures/Kepler-734_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-734 b subtracted; 70,343 points over 246.344 d, white noise 13570 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.760192 d | 2409 | 1.24 | 5.53 | 35 | candidate |
| 3.427623 d | 2539 | 1.14 | 5.174 | 30 | candidate |
| 1.340573 d | 2431 | 0.491 | 5.056 | 72 | candidate |
| 1.032789 d | 2888 | 0.266 | 5.048 | 94 | candidate |
| 1.322318 d | 1844 | 0.814 | 5.034 | 75 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-734 b subtracted; 51,558 points over 1459.45 d, white noise 240.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.95417 d | 117.6 | 0.855 | 5.462 | 0 |  (0 transits with data) |
| 86.20064 d | 130.9 | 4.79 | 5.085 | 11 | candidate |
| 91.5929 d | 232 | 1.68 | 5.046 | 10 | candidate |
| 93.60293 d | 214.5 | 1.57 | 4.872 | 11 | candidate |
| 54.29675 d | 108 | 3.08 | 4.298 | 19 | candidate (single event: one transit carries 70% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

