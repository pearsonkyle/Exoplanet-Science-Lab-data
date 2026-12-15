# Kepler-1566

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237191392 | 7 | 2 min | 123,873 | 2459391 to 2460533 |
| Kepler | kplr005340878 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1566 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 322 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 1900 | folded (SNR 17.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2050 transits folded at one period: T0 2455677.77818 ± 0.00109, P 0.5399168 ± 0.00000143 d, 76.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1566 b subtracted; 123,358 points over 1142.48 d, white noise 11320 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.87919 d | 9045 | 2.12 | 7.275 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 89.75635 d | 9185 | 1.8 | 7.112 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 0.6654994 d | 624.1 | 2.61 | 6.8 | 263 | alias |
| 2.997484 d | 1146 | 3.26 | 6.541 | 56 | candidate |
| 1.992202 d | 1198 | 1.83 | 6.309 | 89 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1566 b subtracted; 50,033 points over 1426.41 d, white noise 260.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.01346 d | 404.7 | 0.432 | 6.569 | 0 |  (0 transits with data) |
| 60.53863 d | 347.8 | 0.84 | 6.239 | 0 |  (0 transits with data) |
| 74.39515 d | 195.8 | 2.38 | 5.742 | 15 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 6, 5.2σ; another planet's transit or a gap's edge?)) |
| 88.68079 d | 290.1 | 1.36 | 5.323 | 8 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 6.5σ; another planet's transit or a gap's edge?)) |
| 93.71362 d | 255.4 | 2.27 | 5.111 | 8 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 5, 5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

