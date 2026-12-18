# Kepler-1288

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120577770 | 10 | 30 min, 2 min | 143,517 | 2458683 to 2460533 |
| Kepler | kplr006269070 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1288 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 93 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| Kepler | 385 | folded (SNR 11.3) | — | 0.00739 +0.00034 −0.00037 | 86.92 +2.14 −2.88 | 0.298 +0.226 −0.206 | 5.45 +0.42 −0.53 | 3.678 +0.204 −0.174 | 55 +5 −5 | ok, 380 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455671.48399 ± 0.00319, P 2.7612542 ± 0.0000212 d, 54.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 29890 m/s, mass < 258.6 M Jup (95%), e held.

![Kepler-1288 b folded, Kepler](figures/Kepler-1288_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1288 b subtracted; 142,890 points over 1849.77 d, white noise 5979 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.23757 d | 3300 | 4.99 | 6.898 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 98.73262 d | 3254 | 5.42 | 6.717 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 65.62489 d | 4481 | 1.82 | 6.612 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 92.56183 d | 1975 | 4.6 | 6.412 | 5 | alias |
| 61.70789 d | 1975 | 4.6 | 6.412 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1288 b subtracted; 50,462 points over 1437.38 d, white noise 118.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.12858 d | 120.4 | 5.78 | 5.66 | 15 | candidate |
| 37.39881 d | 94.5 | 3.93 | 5.52 | 30 | alias (one transit deviates (epoch 22, -3.5σ; another planet's transit or a gap's edge?)) |
| 84.51344 d | 103.6 | 7.85 | 5.234 | 13 | candidate |
| 16.89287 d | 43.99 | 8.19 | 4.973 | 64 | alias |
| 92.90743 d | 101.6 | 6.97 | 4.669 | 12 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 14, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

