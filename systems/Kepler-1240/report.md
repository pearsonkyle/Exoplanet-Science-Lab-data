# Kepler-1240

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258203566 | 8 | 30 min, 2 min | 125,070 | 2458683 to 2460533 |
| Kepler | kplr005339567 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1240 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 215 | folded (SNR 14.8) | — | 0.01064 +0.00067 −0.00065 | 88.12 +1.20 −1.14 | 0.423 +0.191 −0.265 | 12.65 +1.29 −1.21 | 2.649 +0.225 −0.231 | 113 +15 −13 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 232 transits folded at one period: T0 2455677.50723 ± 0.00207, P 4.8663950 ± 0.0000245 d, 118 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1240 b folded, Kepler](figures/Kepler-1240_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1240 b subtracted; 124,532 points over 1849.77 d, white noise 8817 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.36035 d | 7390 | 2.2 | 6.952 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 69.68641 d | 7390 | 2.2 | 6.952 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 39.01863 d | 5847 | 1.57 | 6.901 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 88.01701 d | 6360 | 1.87 | 6.845 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 78.07814 d | 5085 | 2.61 | 6.718 | 3 | alias (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1240 b subtracted; 50,022 points over 1426.41 d, white noise 232.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.422561 d | 126.1 | 0.457 | 5.125 | 0 |  (0 transits with data) |
| 0.687962 d | 40.92 | 0.326 | 5.034 | 0 |  (0 transits with data) |
| 53.42645 d | 135.5 | 2.2 | 4.939 | 19 | candidate |
| 1.513249 d | 46.78 | 0.504 | 4.815 | 0 |  (0 transits with data) |
| 1.389843 d | 40.83 | 0.534 | 4.544 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

