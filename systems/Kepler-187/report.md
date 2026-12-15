# Kepler-187

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269264648 | 4 | 2 min | 73,631 | 2460313 to 2460559 |
| Kepler | kplr008193178 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-187 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 17.1) | — | 0.01002 +0.00039 −0.00035 | 87.11 +1.48 −1.05 | 0.394 +0.124 −0.195 | 7.81 +0.37 −0.33 | 4.508 +0.174 −0.252 | 100 +8 −7 | ok, 273 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 293 transits folded at one period: T0 2455694.96564 ± 0.00371, P 4.9387936 ± 0.0000435 d, 95.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-187 b folded, Kepler](figures/Kepler-187_b_kepler_fold.svg)

## Kepler-187 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 48.4) | — | 0.01936 +0.00033 −0.00035 | 87.67 +0.40 −0.42 | 0.532 +0.066 −0.072 | 13.05 +0.65 −0.65 | 5.423 +0.046 −0.051 | 375 +13 −13 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455693.75163 ± 0.00459, P 10.6402276 ± 0.000116 d, 357 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-187 c folded, Kepler](figures/Kepler-187_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-187 b, Kepler-187 c subtracted; 73,302 points over 246.344 d, white noise 16040 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.758644 d | 3209 | 0.945 | 5.99 | 38 | candidate |
| 12.6076 d | 4628 | 1.86 | 5.931 | 9 | candidate |
| 3.012027 d | 4874 | 0.453 | 5.787 | 32 | candidate |
| 3.662662 d | 1658 | 3.83 | 5.531 | 28 | candidate |
| 16.44463 d | 4597 | 2.1 | 5.288 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-187 b, Kepler-187 c subtracted; 64,588 points over 1459.45 d, white noise 238.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.70527 d | 154.7 | 2.13 | 6.118 | 27 | candidate |
| 3.63324 d | 55.43 | 0.817 | 5.084 | 0 |  (0 transits with data) |
| 1.579379 d | 39.88 | 0.684 | 5.041 | 0 |  (0 transits with data) |
| 1.795535 d | 42.25 | 0.645 | 4.848 | 0 |  (0 transits with data) |
| 3.937748 d | 50.66 | 0.979 | 4.841 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

