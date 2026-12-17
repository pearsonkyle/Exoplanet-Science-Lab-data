# Kepler-343

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63120970 | 4 | 2 min | 73,405 | 2460313 to 2460559 |
| Kepler | kplr006949061 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-343 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 144 | folded (SNR 33) | — | 0.01354 +0.00031 −0.00028 | 89.24 +0.51 −0.52 | 0.200 +0.125 −0.133 | 14.88 +0.41 −0.47 | 4.558 +0.119 −0.126 | 183 +9 −8 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 162 transits folded at one period: T0 2455689.87444 ± 0.00376, P 8.9684660 ± 0.0000799 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-343 b folded, Kepler](figures/Kepler-343_b_kepler_fold.svg)

## Kepler-343 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | folded (SNR 15.6) | — | 0.01567 +0.00083 −0.00083 | 88.13 +0.09 −0.09 | 0.924 +0.009 −0.013 | 28.37 +1.18 −1.09 | 2.645 +0.131 −0.122 | 246 +27 −25 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 63 transits folded at one period: T0 2455703.94564 ± 0.00212, P 23.2218010 ± 0.000117 d, 192 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-343 c folded, Kepler](figures/Kepler-343_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-343 b, Kepler-343 c subtracted; 73,053 points over 246.344 d, white noise 13320 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.26721 d | 4206 | 6.77 | 6.619 | 3 | candidate |
| 0.7893537 d | 646.2 | 5.64 | 6.065 | 135 | candidate |
| 7.083548 d | 1796 | 5.93 | 5.729 | 14 | candidate |
| 1.578505 d | 841.4 | 5.69 | 5.621 | 68 | alias |
| 12.96846 d | 2123 | 6.93 | 5.55 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-343 b, Kepler-343 c subtracted; 64,574 points over 1459.45 d, white noise 185.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.32211 d | 83.11 | 4.52 | 5.785 | 24 | candidate |
| 52.94927 d | 93.3 | 3.16 | 5.565 | 25 | candidate |
| 6.591118 d | 53.4 | 1.1 | 5.398 | 48 | candidate |
| 7.216777 d | 37.41 | 2.3 | 5.238 | 187 | alias |
| 0.9558052 d | 25.36 | 0.637 | 5.114 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

