# HATS-38

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 168281028 | 7 | 30 min, 10 min, 2 min | 71,264 | 2458545 to 2461098 |

## HATS-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 35 | 4.86 | 0.05964 +0.00060 −0.00070 | 86.89 +0.21 −0.18 | 0.531 +0.025 −0.029 | 9.79 +0.15 −0.15 | 3.141 +0.030 −0.030 | 3557 +72 −83 | ok, 35 windows |

**All missions on one line:** 35 times over 7.0 yr; T0 2460017.683311 ± 0.000529, P 4.37503858 ± 2.7e-6 d; χ²ᵣ 0.8817, scatter 4.824 min (median error 4.86 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2.019 ± 264 ms/yr (ΔBIC 3.555).

![O − C of HATS-38 b](figures/HATS-38_b_oc.svg)

![HATS-38 b folded, TESS](figures/HATS-38_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-38 b subtracted; 70,945 points over 2553.83 d, white noise 2668 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.44753 d | 945 | 3.92 | 5.884 | 3 | candidate |
| 7.202328 d | 603.4 | 1.19 | 5.347 | 18 | candidate |
| 5.431896 d | 523.8 | 1.07 | 5.213 | 27 | alias |
| 3.75457 d | 385.6 | 1.4 | 4.945 | 36 | unstable |
| 13.99779 d | 387.5 | 5.47 | 4.748 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

