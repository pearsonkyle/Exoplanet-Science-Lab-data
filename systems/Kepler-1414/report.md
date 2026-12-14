# Kepler-1414

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164828419 | 6 | 2 min | 103,545 | 2459391 to 2460533 |
| Kepler | kplr006929841 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1414 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| Kepler | 292 | folded (SNR 15.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 321 transits folded at one period: T0 2455677.48259 ± 0.00124, P 3.5157741 ± 0.0000106 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1414 b subtracted; 103,116 points over 1142.48 d, white noise 18390 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8511047 d | 1447 | 1.52 | 5.875 | 167 | alias |
| 0.5673844 d | 968.1 | 2.1 | 5.645 | 254 | alias |
| 2.836898 d | 3182 | 0.96 | 5.564 | 48 | alias |
| 0.5409898 d | 2823 | 0.195 | 5.246 | 262 | candidate |
| 25.6648 d | 7610 | 1.08 | 5.108 | 6 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1414 b subtracted; 50,001 points over 1426.41 d, white noise 309.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.96753 d | 229.4 | 1.39 | 6.527 | 32 | candidate (one transit deviates (epoch 24, 6.1σ; another planet's transit or a gap's edge?)) |
| 17.66616 d | 140.4 | 2.07 | 6.172 | 61 | candidate |
| 82.46843 d | 331.9 | 1.73 | 6.115 | 12 | alias |
| 68.97126 d | 132.5 | 6.54 | 5.58 | 17 | candidate |
| 30.3474 d | 294.5 | 0.635 | 5.188 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

