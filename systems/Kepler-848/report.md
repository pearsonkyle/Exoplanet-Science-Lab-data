# Kepler-848

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26817863 | 4 | 2 min | 67,234 | 2460313 to 2460559 |
| Kepler | kplr011193263 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-848 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 196 | folded (SNR 32.9) | — | 0.01299 +0.00026 −0.00030 | 85.02 +0.61 −0.52 | 0.635 +0.041 −0.053 | 7.31 +0.35 −0.29 | 5.727 +0.143 −0.129 | 169 +7 −8 | ok, 196 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 209 transits folded at one period: T0 2455695.33899 ± 0.00491, P 6.9113498 ± 0.0000805 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-848 b folded, Kepler](figures/Kepler-848_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-848 b subtracted; 66,847 points over 246.343 d, white noise 9510 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.63393 d | 2271 | 4.18 | 5.344 | 5 | candidate |
| 6.691496 d | 2258 | 1.61 | 5.331 | 14 | unstable |
| 2.811745 d | 774.4 | 5.12 | 5.302 | 34 | candidate |
| 1.559179 d | 1521 | 0.813 | 5.195 | 57 | candidate |
| 0.6527733 d | 382.1 | 4.31 | 5.091 | 151 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-848 b subtracted; 64,578 points over 1459.45 d, white noise 183.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.67138 d | 118.1 | 2.94 | 6.028 | 19 | candidate |
| 56.48621 d | 101 | 2.78 | 5.617 | 25 | candidate |
| 0.6285027 d | 29.02 | 0.339 | 5.305 | 0 |  (0 transits with data) |
| 8.189353 d | 57.59 | 1.07 | 5.201 | 31 | candidate |
| 4.840204 d | 42.23 | 1.13 | 5.071 | 83 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

