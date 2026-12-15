# Kepler-1454

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267570002 | 3 | 2 min | 46,126 | 2460480 to 2460559 |
| Kepler | kplr011177676 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1454 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 7.84) | — | 0.01487 +0.00094 −0.00093 | 89.74 +0.17 −0.16 | 0.279 +0.163 −0.179 | 60.70 +2.25 −2.33 | 5.738 +0.212 −0.267 | 221 +29 −27 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455713.95212 ± 0.00785, P 47.0321420 ± 0.000876 d, 203 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1454 b folded, Kepler](figures/Kepler-1454_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1454 b subtracted; 45,856 points over 79.3178 d, white noise 16770 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.78973 d | 7778 | 1.56 | 5.647 | 4 | candidate |
| 18.54448 d | 8032 | 1.38 | 5.52 | 4 | candidate |
| 9.855203 d | 8731 | 0.801 | 5.447 | 6 | candidate |
| 10.22555 d | 8989 | 0.624 | 5.38 | 7 | candidate |
| 4.156148 d | 4870 | 0.944 | 5.237 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1454 b subtracted; 51,326 points over 1459.45 d, white noise 365.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.10421 d | 357.4 | 2.19 | 6.318 | 12 | candidate |
| 16.15177 d | 231.1 | 0.869 | 6.083 | 0 |  (0 transits with data) |
| 15.11819 d | 171.3 | 1.45 | 5.938 | 65 | candidate |
| 42.58634 d | 222.2 | 2.15 | 5.738 | 27 | candidate |
| 25.89265 d | 162.8 | 2.42 | 5.737 | 43 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

