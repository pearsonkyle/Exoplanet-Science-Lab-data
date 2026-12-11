# HD 15906

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 4646810 | 4 | 2 min | 56,679 | 2458411 to 2461345 |

## HD 15906 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 11.4) | — | 0.02687 +0.00157 −0.00132 | 88.07 +0.06 −0.06 | 0.847 +0.021 −0.020 | 25.14 +0.34 −0.33 | 1.929 +0.089 −0.101 | 722 +87 −69 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 12 transits folded at one period: T0 2459880.24341 ± 0.00135, P 10.9246217 ± 0.0000174 d, 621 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 15906 b folded, TESS](figures/HD_15906_b_tess_fold.svg)

## HD 15906 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 15906 b, HD 15906 c subtracted; 56,173 points over 2934.33 d, white noise 703.4 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 5.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.58334 d | 810.6 | 1.94 | 12.62 | 5 | residue |
| 20.46804 d | 887.8 | 5.71 | 11.43 | 3 | unstable |
| 51.7924 d | 864.8 | 1.42 | 10.46 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 48.33958 d | 864.8 | 1.42 | 10.46 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 45.31835 d | 864.8 | 1.42 | 10.46 | 3 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

