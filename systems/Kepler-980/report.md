# Kepler-980

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271162671 | 4 | 2 min | 73,433 | 2460313 to 2460559 |
| Kepler | kplr008826168 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-980 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 44.8) | — | 0.02000 +0.00036 −0.00036 | 87.45 +0.20 −0.20 | 0.766 +0.025 −0.029 | 17.24 +0.78 −0.75 | 3.451 +0.078 −0.079 | 400 +15 −14 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455695.62403 ± 0.00279, P 11.5510830 ± 0.0000764 d, 348 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the amplitude is not measured: K < 29690 m/s, mass < 422.7 M Jup (95%), e held.

![Kepler-980 b folded, Kepler](figures/Kepler-980_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-980 b subtracted; 73,084 points over 246.344 d, white noise 12010 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.68894 d | 5548 | 3.02 | 5.823 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 0.6016455 d | 855.4 | 1.17 | 5.199 | 175 | alias |
| 16.01388 d | 4044 | 1.87 | 5.149 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 8.488859 d | 3133 | 1.05 | 5.124 | 14 | alias |
| 9.237232 d | 3822 | 0.998 | 5.097 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-980 b subtracted; 64,561 points over 1459.45 d, white noise 184.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.16441 d | 66.23 | 3.76 | 6.228 | 51 | candidate |
| 10.27943 d | 48.75 | 2.24 | 5.437 | 121 | candidate |
| 6.681006 d | 38.22 | 2.11 | 5.354 | 204 | alias |
| 7.447932 d | 41.55 | 2.01 | 5.349 | 180 | candidate |
| 6.902579 d | 42.88 | 1.76 | 5.285 | 187 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

