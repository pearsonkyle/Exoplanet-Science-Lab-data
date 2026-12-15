# Kepler-1483

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271752712 | 4 | 2 min | 73,890 | 2460313 to 2460559 |
| Kepler | kplr006705026 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1483 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | folded (SNR 10.3) | — | 0.00900 +0.00042 −0.00046 | 88.81 +0.75 −0.63 | 0.333 +0.150 −0.206 | 15.84 +0.83 −0.86 | 4.329 +0.180 −0.153 | 81 +8 −8 | ok, 138 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455696.20875 ± 0.00441, P 9.5085342 ± 0.0000995 d, 73.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1483 b folded, Kepler](figures/Kepler-1483_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1483 b subtracted; 73,564 points over 246.344 d, white noise 19310 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.01791 d | 11020 | 2.9 | 5.915 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 4.922254 d | 4152 | 1.57 | 5.675 | 21 | candidate |
| 10.6652 d | 3373 | 4.44 | 5.458 | 10 | candidate (single event: one transit carries 51% of the SNR²) |
| 9.844443 d | 5787 | 1.56 | 5.439 | 10 | alias |
| 2.920648 d | 1852 | 3.99 | 5.418 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1483 b subtracted; 64,559 points over 1459.45 d, white noise 220.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.1091 d | 86.36 | 7.15 | 8.229 | 40 | threshold |
| 68.21636 d | 90.11 | 7 | 6.398 | 22 | alias |
| 3.315331 d | 70.74 | 0.568 | 6.102 | 0 |  (0 transits with data) |
| 7.938956 d | 83 | 0.907 | 5.797 | 0 |  (0 transits with data) |
| 7.34705 d | 71.43 | 0.96 | 5.41 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

