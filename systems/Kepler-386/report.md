# Kepler-386

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267669725 | 3 | 2 min | 46,585 | 2460480 to 2460559 |
| Kepler | kplr011080405 | 16 | 29 min, 59 s | 160,817 | 2455003 to 2456391 |

## Kepler-386 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 8.91) | — | 0.01375 +0.00073 −0.00068 | 89.51 +0.32 −0.38 | 0.220 +0.165 −0.142 | 25.82 +0.96 −0.91 | 3.564 +0.132 −0.143 | 189 +21 −18 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455701.17591 ± 0.00425, P 12.3102136 ± 0.00013 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-386 b folded, Kepler](figures/Kepler-386_b_kepler_fold.svg)

## Kepler-386 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | folded (SNR 11.9) | — | 0.01804 +0.00076 −0.00081 | 89.58 +0.26 −0.21 | 0.314 +0.141 −0.190 | 42.10 +1.90 −1.82 | 4.383 +0.197 −0.171 | 325 +28 −29 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455684.84588 ± 0.00386, P 25.1934271 ± 0.000243 d, 317 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-386 c folded, Kepler](figures/Kepler-386_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-386 b, Kepler-386 c subtracted; 46,326 points over 79.3182 d, white noise 33910 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.811216 d | 6606 | 0.41 | 5.601 | 79 | alias |
| 7.226514 d | 15060 | 0.608 | 5.145 | 10 | candidate |
| 2.137358 d | 7449 | 0.752 | 5.121 | 29 | candidate |
| 2.111728 d | 10510 | 0.317 | 5.038 | 33 | candidate |
| 2.652803 d | 11280 | 0.366 | 5.002 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-386 b, Kepler-386 c subtracted; 160,312 points over 1388.16 d, white noise 482.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.648855 d | 239.1 | 0.369 | 6.064 | 16 | alias |
| 2.955576 d | 154.9 | 0.492 | 5.733 | 26 | alias |
| 7.547281 d | 201.6 | 0.672 | 5.552 | 11 | alias |
| 4.520094 d | 186 | 0.467 | 5.404 | 16 | alias |
| 2.114055 d | 76.38 | 1.27 | 5.385 | 333 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

