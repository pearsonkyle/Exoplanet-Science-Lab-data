# Kepler-1165

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158326744 | 4 | 2 min | 70,058 | 2460313 to 2460559 |
| Kepler | kplr008613535 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1165 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 19.3) | — | 0.01129 +0.00031 −0.00033 | 89.01 +0.69 −0.91 | 0.208 +0.170 −0.144 | 12.02 +0.38 −0.61 | 5.930 +0.134 −0.111 | 127 +7 −7 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 153 transits folded at one period: T0 2455693.53311 ± 0.00527, P 9.4785066 ± 0.000118 d, 123 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1165 b folded, Kepler](figures/Kepler-1165_b_kepler_fold.svg)

## Kepler-1165 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 47 | folded (SNR 19.3) | — | 0.01500 +0.00054 −0.00048 | 89.36 +0.45 −0.54 | 0.375 +0.220 −0.257 | 33.37 +2.22 −4.54 | 6.483 +0.110 −0.090 | 225 +16 −14 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455700.10474 ± 0.00582, P 29.9685308 ± 0.000414 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1165 c folded, Kepler](figures/Kepler-1165_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1165 b, Kepler-1165 c subtracted; 69,713 points over 246.342 d, white noise 14960 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.536569 d | 4509 | 1.14 | 5.537 | 15 | candidate |
| 0.5025921 d | 1343 | 0.853 | 5.448 | 197 | candidate |
| 0.8099866 d | 1407 | 1.25 | 5.329 | 120 | candidate |
| 19.16862 d | 4473 | 2.54 | 5.32 | 6 | candidate (single event: one transit carries 55% of the SNR²) |
| 1.005172 d | 1870 | 0.821 | 5.311 | 100 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1165 b, Kepler-1165 c subtracted; 64,575 points over 1459.45 d, white noise 232.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.59483 d | 49.23 | 6.59 | 6.381 | 89 | candidate |
| 12.71711 d | 50.27 | 4.47 | 5.763 | 104 | candidate |
| 4.120244 d | 63.01 | 0.824 | 5.371 | 0 |  (0 transits with data) |
| 4.989168 d | 60.67 | 0.954 | 5.07 | 0 |  (0 transits with data) |
| 2.528748 d | 24.42 | 2.81 | 4.931 | 534 | alias (one transit deviates (epoch 39, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

