# Kepler-232

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27686898 | 4 | 2 min | 67,819 | 2460368 to 2460584 |
| Kepler | kplr012366084 | 18 | 29 min, 59 s | 188,799 | 2454965 to 2456424 |

## Kepler-232 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | folded (SNR 59.4) | — | 0.02859 +0.00067 −0.00078 | 87.61 +1.00 −0.76 | 0.415 +0.103 −0.161 | 9.97 +0.57 −0.57 | 3.204 +0.055 −0.052 | 818 +39 −44 | ok, 278 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 304 transits folded at one period: T0 2455695.28902 ± 0.00268, P 4.4312418 ± 0.0000282 d, 837 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-232 b folded, Kepler](figures/Kepler-232_b_kepler_fold.svg)

## Kepler-232 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 34.4) | — | 0.03434 +0.00097 −0.00096 | 87.42 +0.17 −0.18 | 0.859 +0.017 −0.018 | 19.07 +0.97 −0.96 | 2.629 +0.057 −0.055 | 1179 +68 −65 | ok, 103 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455695.12965 ± 0.00204, P 11.3793779 ± 0.0000551 d, 884 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-232 c folded, Kepler](figures/Kepler-232_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-232 b, Kepler-232 c subtracted; 67,490 points over 216.64 d, white noise 33730 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.116461 d | 8719 | 0.673 | 5.919 | 44 | candidate |
| 9.036985 d | 15040 | 0.773 | 5.397 | 10 | candidate |
| 33.14465 d | 22040 | 1.68 | 5.357 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.175662 d | 6873 | 0.435 | 5.132 | 80 | candidate |
| 2.643559 d | 6544 | 0.923 | 4.841 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-232 b, Kepler-232 c subtracted; 188,325 points over 1459.45 d, white noise 517.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5893739 d | 57.52 | 1.67 | 8.286 | 2042 | threshold |
| 2.946854 d | 129.4 | 1 | 6.469 | 43 | alias |
| 1.178712 d | 60.36 | 1.74 | 6.261 | 1025 | alias |
| 1.768113 d | 65.44 | 1.77 | 5.64 | 694 | alias |
| 0.9822838 d | 51.4 | 1.29 | 5.065 | 812 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

