# HATS-44

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 32499655 | 8 | 2 min | 132,414 | 2458438 to 2461345 |

## HATS-44 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | folded (SNR 53.3) | — | 0.12483 +0.00352 −0.00286 | 84.80 +0.25 −0.26 | 0.858 +0.016 −0.017 | 9.45 +0.31 −0.31 | 1.620 +0.037 −0.035 | 15582 +890 −706 | ok, 69 windows |

TESS: too shallow to time transit by transit; all 89 transits folded at one period: T0 2459891.78349 ± 0.00106, P 2.7439001 ± 0.00000346 d, 11800 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-44 b folded, TESS](figures/HATS-44_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-44 b subtracted; 131,385 points over 2907.14 d, white noise 9794 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.43866 d | 7726 | 2.11 | 6.282 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 95.71554 d | 4922 | 1.79 | 5.711 | 4 | candidate |
| 1.735143 d | 2036 | 0.285 | 5.597 | 107 | candidate |
| 38.62665 d | 5396 | 1.04 | 5.576 | 4 | candidate |
| 11.44499 d | 2263 | 1.43 | 5.269 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

