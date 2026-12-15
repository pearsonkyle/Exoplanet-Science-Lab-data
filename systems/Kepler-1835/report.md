# Kepler-1835

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351799800 | 2 | 2 min | 30,248 | 2460313 to 2460506 |
| Kepler | kplr008073806 | 9 | 29 min | 31,074 | 2454965 to 2456424 |

## Kepler-1835 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.29) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 18.3) | — | 0.02547 +0.00089 −0.00094 | 88.17 +0.40 −0.34 | 0.599 +0.070 −0.096 | 18.75 +1.37 −1.19 | 4.048 +0.141 −0.108 | 649 +46 −47 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455695.96655 ± 0.00346, P 11.9640257 ± 0.0000982 d, 589 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1835 b folded, Kepler](figures/Kepler-1835_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1835 b subtracted; 30,030 points over 193.437 d, white noise 29200 ppm; periods 0.5 to 32.43 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.906558 d | 17660 | 0.498 | 6.598 | 11 | candidate |
| 14.18393 d | 21330 | 1.06 | 5.852 | 3 | candidate |
| 5.490287 d | 12800 | 0.859 | 5.687 | 9 | candidate |
| 8.409775 d | 22600 | 0.447 | 5.653 | 5 | candidate |
| 7.961504 d | 13900 | 1.1 | 5.163 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1835 b subtracted; 30,961 points over 1459.45 d, white noise 609 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.55168 d | 362 | 1.12 | 5.865 | 15 | unstable |
| 2.429929 d | 125.8 | 1.42 | 5.24 | 225 | candidate |
| 6.597508 d | 222 | 1.22 | 5.232 | 50 | candidate |
| 5.878363 d | 171.4 | 1.89 | 5.186 | 108 | candidate |
| 9.130121 d | 285.3 | 1.02 | 5.151 | 2 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

