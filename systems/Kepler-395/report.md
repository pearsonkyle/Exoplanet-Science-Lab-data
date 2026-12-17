# Kepler-395

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008890150 | 24 | 29 min, 59 s | 552,148 | 2454965 to 2456424 |

## Kepler-395 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 166 | folded (SNR 9.41) | — | 0.01817 +0.00229 −0.00225 | 88.11 +0.52 −0.23 | 0.715 +0.064 −0.193 | 21.51 +0.83 −0.77 | 1.812 +0.359 −0.148 | 330 +89 −77 | ok, 51 windows |

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455695.78323 ± 0.00195, P 7.0542710 ± 0.0000327 d, 293 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-395 b folded, Kepler](figures/Kepler-395_b_kepler_fold.svg)

## Kepler-395 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 35 | folded (SNR 7.92) | — | 0.01861 +0.00110 −0.00109 | 89.74 +0.17 −0.14 | 0.285 +0.143 −0.181 | 62.38 +2.07 −2.20 | 4.164 +0.149 −0.170 | 346 +42 −39 | ok, 35 windows |

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455677.00364 ± 0.00541, P 34.9898144 ± 0.000449 d, 320 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-395 c folded, Kepler](figures/Kepler-395_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-395 b, Kepler-395 c subtracted; 550,585 points over 1459.46 d, white noise 670.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.07053 d | 464.6 | 3.74 | 6.707 | 13 | alias |
| 49.27484 d | 345.3 | 3.42 | 6.11 | 22 | alias |
| 2.566956 d | 254.6 | 0.344 | 5.892 | 137 | candidate |
| 3.927058 d | 264.8 | 0.43 | 5.516 | 87 | alias |
| 4.153581 d | 206.9 | 0.735 | 5.464 | 81 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

