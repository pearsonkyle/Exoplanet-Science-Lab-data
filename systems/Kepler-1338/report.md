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

**TESS:** Kepler-1338 b subtracted; 122,954 points over 1849.77 d, white noise 7575 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.9088 d | 4206 | 5.97 | 7.96 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 96.99142 d | 4204 | 5.97 | 7.955 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 87.65325 d | 3195 | 5.92 | 7.806 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 95.33464 d | 3312 | 7.08 | 7.455 | 2 | candidate (single event: one transit carries 70% of the SNR²; odd/even depths differ by 3.0σ) |
| 55.48378 d | 4566 | 1.84 | 7.441 | 4 | candidate |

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
