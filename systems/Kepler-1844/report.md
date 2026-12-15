# Kepler-1844

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137817056 | 2 | 2 min | 36,299 | 2460313 to 2460367 |
| Kepler | kplr002718778 | 14 | 29 min | 54,967 | 2455185 to 2456424 |

## Kepler-1844 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 290 | folded (SNR 19.8) | — | 0.01914 +0.00060 −0.00053 | 87.75 +1.48 −1.52 | 0.310 +0.173 −0.198 | 7.88 +0.35 −0.57 | 3.696 +0.074 −0.064 | 366 +23 −20 | ok, 287 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 312 transits folded at one period: T0 2455805.25123 ± 0.00314, P 3.9245224 ± 0.0000344 d, 343 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1844 b folded, Kepler](figures/Kepler-1844_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1844 b subtracted; 36,075 points over 54.5765 d, white noise 64950 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.280189 d | 13540 | 2.34 | 5.427 | 15 | candidate |
| 2.953377 d | 10160 | 3.01 | 5.12 | 17 | alias |
| 23.96868 d | 38020 | 1.79 | 5.016 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 3.342081 d | 34950 | 0.323 | 4.887 | 14 | candidate |
| 9.590824 d | 13680 | 3.63 | 4.676 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1844 b subtracted; 54,813 points over 1238.5 d, white noise 755 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.342709 d | 177.3 | 0.401 | 5.832 | 0 |  (0 transits with data) |
| 1.410123 d | 210.4 | 0.282 | 5.6 | 0 |  (0 transits with data) |
| 2.505637 d | 205.8 | 0.494 | 5.469 | 0 |  (0 transits with data) |
| 3.614091 d | 187.2 | 0.712 | 4.955 | 0 |  (0 transits with data) |
| 1.086801 d | 99.6 | 0.696 | 4.81 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

