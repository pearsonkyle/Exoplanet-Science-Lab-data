# Kepler-988

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159446957 | 8 | 10 min, 3 min, 2 min | 73,403 | 2459391 to 2460559 |
| Kepler | kplr006773862 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-988 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 42.1) | — | 0.03891 +0.00135 −0.00125 | 88.59 +0.06 −0.07 | 0.911 +0.009 −0.010 | 36.98 +1.38 −1.40 | 1.837 +0.049 −0.049 | 1514 +107 −96 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455698.69860 ± 0.00132, P 17.7607067 ± 0.0000555 d, 1170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-988 b folded, Kepler](figures/Kepler-988_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-988 b subtracted; 73,070 points over 1168.56 d, white noise 12560 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.8114 d | 34410 | 0.625 | 6.721 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 79.20589 d | 27210 | 0.644 | 6.357 | 3 | alias |
| 40.17188 d | 20060 | 1.05 | 6.264 | 3 | candidate |
| 7.159461 d | 5352 | 1.23 | 6.124 | 32 | alias |
| 49.19802 d | 16510 | 1.05 | 6.11 | 4 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-988 b subtracted; 64,550 points over 1459.45 d, white noise 367.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.668194 d | 200.8 | 0.339 | 6.262 | 0 |  (0 transits with data) |
| 4.326523 d | 156.8 | 0.4 | 5.947 | 0 |  (0 transits with data) |
| 15.22277 d | 197.7 | 0.933 | 5.877 | 0 |  (0 transits with data) |
| 5.263484 d | 120.3 | 0.772 | 5.76 | 0 |  (0 transits with data) |
| 7.117792 d | 172.9 | 0.503 | 5.734 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

