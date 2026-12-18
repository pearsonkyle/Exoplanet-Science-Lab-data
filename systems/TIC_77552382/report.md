# TIC 77552382

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 77552382 | 4 | 30 min, 10 min, 3 min | 25,675 | 2458518 to 2460747 |

## TIC 77552382 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 18) | — | 0.06042 +0.00222 −0.00211 | 88.13 +0.94 −0.77 | 0.361 +0.130 −0.174 | 11.06 +0.46 −0.52 | 2.415 +0.071 −0.075 | 3651 +273 −251 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 32 transits folded at one period: T0 2459632.08026 ± 0.00181, P 3.5102715 ± 0.00000987 d, 3860 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 3152 m/s, mass < 21.19 M Jup (95%), e held.

![TIC 77552382 b folded, TESS](figures/TIC_77552382_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 77552382 b subtracted; 25,546 points over 2228.89 d, white noise 2763 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 57.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.84388 d | 221200 | 2.64 | 164 | 1 | alias (1 transit with data; odd/even depths differ by 107.1σ (6835 and 222163 ppm): an eclipsing binary at 87.6878 d?) |
| 46.58421 d | 219700 | 2.65 | 163.8 | 1 | alias (1 transit with data) |
| 41.40818 d | 219700 | 2.65 | 163.8 | 1 | alias (1 transit with data) |
| 37.26736 d | 219700 | 2.65 | 163.8 | 1 | alias (1 transit with data) |
| 53.23909 d | 219700 | 2.65 | 163.8 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

