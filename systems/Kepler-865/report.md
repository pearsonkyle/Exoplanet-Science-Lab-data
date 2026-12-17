# Kepler-865

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273499989 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr007841925 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-865 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | 78 | 11 | 0.02533 +0.00032 −0.00028 | 89.76 +0.16 −0.23 | 0.107 +0.102 −0.074 | 26.14 +0.35 −0.43 | 4.209 +0.046 −0.046 | 642 +16 −14 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 78 times over 3.9 yr; T0 2455596.805827 ± 0.000795, P 14.16402242 ± 2.9e-5 d; χ²ᵣ 0.7507, scatter 11.37 min (median error 11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 58.45 ± 4760 ms/yr (ΔBIC 4.357).

![O − C of Kepler-865 b](figures/Kepler-865_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-865 b folded, Kepler](figures/Kepler-865_b_kepler_fold.svg)

## Kepler-865 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 9.96) | — | 0.00914 +0.00050 −0.00053 | 88.63 +0.72 −0.54 | 0.408 +0.139 −0.210 | 16.95 +0.67 −0.78 | 2.584 +0.152 −0.163 | 83 +9 −9 | ok, 200 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 234 transits folded at one period: T0 2455696.35602 ± 0.00248, P 6.2092167 ± 0.0000366 d, 84.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-865 c folded, Kepler](figures/Kepler-865_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-865 b, Kepler-865 c subtracted; 74,315 points over 246.344 d, white noise 17930 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.276545 d | 5317 | 0.745 | 5.184 | 20 | candidate |
| 1.237711 d | 3278 | 0.462 | 5.098 | 83 | alias |
| 1.080174 d | 3077 | 0.462 | 5.092 | 93 | candidate |
| 1.418583 d | 1153 | 3.49 | 4.924 | 75 | candidate |
| 2.643347 d | 3777 | 0.644 | 4.729 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-865 b, Kepler-865 c subtracted; 64,580 points over 1459.45 d, white noise 237 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8405966 d | 38.67 | 1.36 | 9.432 | 1174 | threshold |
| 90.18095 d | 780.2 | 0.425 | 9.292 | 0 |  (0 transits with data) |
| 1.681193 d | 39.71 | 1.43 | 7.029 | 699 | alias |
| 2.521779 d | 48.48 | 1.27 | 6.605 | 297 | alias |
| 4.202979 d | 71.15 | 0.815 | 6.009 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

