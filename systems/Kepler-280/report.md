# Kepler-280

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159716174 | 4 | 2 min | 73,166 | 2460313 to 2460559 |
| Kepler | kplr006690082 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-280 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 625 | folded (SNR 42.9) | — | 0.01508 +0.00100 −0.00078 | 85.87 +1.27 −1.31 | 0.504 +0.170 −0.143 | 7.09 +0.29 −0.28 | 2.056 +0.096 −0.297 | 227 +31 −23 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 674 transits folded at one period: T0 2455694.10408 ± 0.00183, P 2.1395608 ± 0.00000931 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-280 b folded, Kepler](figures/Kepler-280_b_kepler_fold.svg)

## Kepler-280 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 266 | folded (SNR 30.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 301 transits folded at one period: T0 2455693.51202 ± 0.000817, P 4.8071111 ± 0.00000933 d, 347 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-280 b, Kepler-280 c subtracted; 72,819 points over 246.344 d, white noise 15880 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.72555 d | 9692 | 2.03 | 5.901 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 21.80256 d | 6530 | 1.38 | 5.677 | 6 | candidate |
| 14.55646 d | 7984 | 0.927 | 5.432 | 6 | candidate (single event: one transit carries 50% of the SNR²) |
| 4.355901 d | 3653 | 0.966 | 5.159 | 23 | candidate |
| 2.130418 d | 2623 | 0.761 | 4.862 | 50 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-280 b, Kepler-280 c subtracted; 64,576 points over 1459.45 d, white noise 227.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.65091 d | 113.8 | 1.47 | 6.228 | 64 | alias |
| 9.825479 d | 76.91 | 1.49 | 5.984 | 128 | candidate |
| 0.8034226 d | 51.84 | 0.223 | 5.483 | 0 |  (0 transits with data) |
| 1.749035 d | 50.29 | 0.486 | 5.336 | 0 |  (0 transits with data) |
| 1.408753 d | 56.73 | 0.292 | 5.187 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

