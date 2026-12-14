# Kepler-1113

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122062725 | 2 | 2 min | 34,115 | 2460480 to 2460533 |
| Kepler | kplr004254466 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 20) | — | 0.02239 +0.00156 −0.00158 | 89.12 +0.45 −0.37 | 0.767 +0.096 −0.268 | 50.32 +17.65 −10.72 | 4.348 +0.220 −0.165 | 501 +72 −68 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455678.58725 ± 0.00372, P 42.3006608 ± 0.000373 d, 424 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1113 b folded, Kepler](figures/Kepler-1113_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1113 b subtracted; 33,892 points over 53.249 d, white noise 19900 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.315593 d | 14850 | 0.495 | 6.906 | 7 | candidate |
| 17.0038 d | 12810 | 1.21 | 5.833 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 25.08467 d | 9349 | 3.26 | 5.443 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 5.252345 d | 5751 | 1.29 | 4.958 | 10 | candidate |
| 3.747934 d | 6208 | 0.865 | 4.954 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1113 b subtracted; 64,566 points over 1459.45 d, white noise 297.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.14049 d | 155.6 | 0.607 | 5.86 | 0 |  (0 transits with data) |
| 18.07948 d | 118.4 | 1.58 | 5.519 | 76 | candidate |
| 3.63202 d | 64.07 | 1.05 | 5.344 | 42 | candidate |
| 13.95504 d | 106.7 | 1.45 | 5.319 | 84 | alias |
| 8.865181 d | 93.08 | 1.15 | 5.136 | 53 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

