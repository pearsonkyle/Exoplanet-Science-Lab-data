# Kepler-1338

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120105633 | 8 | 30 min, 2 min | 123,513 | 2458683 to 2460533 |
| Kepler | kplr006265792 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1338 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 211 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 1102 | folded (SNR 19.1) | — | 0.00782 +0.00030 −0.00030 | 77.75 +1.35 −1.41 | 0.705 +0.048 −0.058 | 3.31 +0.15 −0.15 | 1.607 +0.085 −0.086 | 61 +5 −5 | ok, 1098 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1191 transits folded at one period: T0 2455677.76223 ± 0.00137, P 0.9351152 ± 0.00000311 d, 55.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 8949 m/s, mass < 47.55 M Jup (95%), e held.

![Kepler-1338 b folded, Kepler](figures/Kepler-1338_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1338 b subtracted; 122,942 points over 1849.77 d, white noise 7601 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Listed: 63.17588 d (6150 ppm, SNR 8.567, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.0959 d | 6316 | 5.94 | 8.637 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 63.17588 d | 6150 | 5.06 | 8.567 | 3 | candidate |
| 96.99231 d | 3690 | 7.6 | 7.973 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 88.90961 d | 3687 | 7.6 | 7.968 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 87.65471 d | 3056 | 6.44 | 7.831 | 3 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1338 b subtracted; 50,029 points over 1426.41 d, white noise 152.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5583265 d | 21.29 | 0.469 | 5.159 | 0 |  (0 transits with data) |
| 6.609839 d | 46.93 | 0.896 | 4.616 | 0 |  (0 transits with data) |
| 11.46918 d | 50.71 | 1.18 | 4.353 | 40 | candidate |
| 1.90653 d | 23.42 | 0.919 | 4.328 | 0 |  (0 transits with data) |
| 0.9022293 d | 11.34 | 1.83 | 4.282 | 1131 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

