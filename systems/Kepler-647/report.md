# Kepler-647

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164786172 | 4 | 2 min | 69,903 | 2460313 to 2460559 |
| Kepler | kplr008480285 | 16 | 29 min, 59 s | 99,212 | 2454965 to 2456424 |

## Kepler-647 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 13.1) | — | 0.00915 +0.00039 −0.00039 | 88.78 +0.62 −0.41 | 0.395 +0.114 −0.198 | 18.33 +0.80 −0.78 | 6.248 +0.294 −0.265 | 84 +7 −7 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455690.94925 ± 0.0055, P 16.2255320 ± 0.000212 d, 80.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-647 b folded, Kepler](figures/Kepler-647_b_kepler_fold.svg)

## Kepler-647 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 53.1) | — | 0.01973 +0.00027 −0.00026 | 89.44 +0.33 −0.28 | 0.268 +0.118 −0.158 | 27.36 +0.85 −1.10 | 8.144 +0.050 −0.059 | 389 +11 −10 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455704.69472 ± 0.00712, P 29.6662438 ± 0.000501 d, 391 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-647 c folded, Kepler](figures/Kepler-647_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-647 b, Kepler-647 c subtracted; 69,554 points over 246.343 d, white noise 9247 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9530668 d | 1411 | 0.69 | 6.248 | 103 | candidate |
| 1.895135 d | 1728 | 0.863 | 6.02 | 51 | candidate |
| 11.2656 d | 3205 | 1.15 | 5.74 | 10 | candidate |
| 12.32737 d | 2792 | 2.07 | 5.138 | 6 | candidate |
| 0.6415499 d | 1386 | 0.324 | 5.087 | 150 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-647 b, Kepler-647 c subtracted; 98,891 points over 1459.45 d, white noise 169 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.695935 d | 36.87 | 1.87 | 5.51 | 217 | candidate |
| 4.731599 d | 51.82 | 0.718 | 5.256 | 6 | candidate |
| 10.91416 d | 28.37 | 5.47 | 5.238 | 115 | alias |
| 12.20544 d | 65.73 | 1.11 | 5.117 | 29 | alias |
| 3.566088 d | 42.53 | 0.679 | 4.783 | 7 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

