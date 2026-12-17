# Kepler-330

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158727691 | 1 | 2 min | 18,136 | 2460533 to 2460559 |
| Kepler | kplr008680979 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-330 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | folded (SNR 15.2) | — | 0.01526 +0.00063 −0.00057 | 89.03 +0.53 −0.39 | 0.350 +0.132 −0.188 | 20.65 +0.71 −0.80 | 2.907 +0.122 −0.136 | 233 +20 −17 | ok, 159 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 175 transits folded at one period: T0 2455697.33488 ± 0.0024, P 8.2597924 ± 0.0000471 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-330 b folded, Kepler](figures/Kepler-330_b_kepler_fold.svg)

## Kepler-330 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 29.7) | — | 0.02286 +0.00044 −0.00048 | 89.73 +0.18 −0.23 | 0.149 +0.121 −0.099 | 31.50 +0.56 −0.78 | 3.898 +0.052 −0.040 | 523 +20 −22 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455694.29550 ± 0.00331, P 15.9553737 ± 0.000125 d, 537 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-330 c folded, Kepler](figures/Kepler-330_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-330 b, Kepler-330 c subtracted; 18,059 points over 25.8106 d, white noise 24210 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.939201 d | 17560 | 0.561 | 5.275 | 4 | candidate |
| 3.225441 d | 12150 | 0.579 | 5.245 | 8 | candidate |
| 0.8054412 d | 8930 | 0.254 | 5.016 | 31 | candidate |
| 5.662955 d | 13850 | 0.812 | 5.003 | 4 | candidate |
| 1.66995 d | 7596 | 0.768 | 4.994 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-330 b, Kepler-330 c subtracted; 64,561 points over 1459.45 d, white noise 398.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.597114 d | 182.8 | 0.371 | 5.902 | 0 |  (0 transits with data) |
| 8.375011 d | 125.2 | 1.41 | 5.87 | 133 | residue |
| 1.950139 d | 104.3 | 0.428 | 5.67 | 0 |  (0 transits with data) |
| 3.290243 d | 91.48 | 0.959 | 5.638 | 0 |  (0 transits with data) |
| 1.673361 d | 72.83 | 0.759 | 5.638 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

