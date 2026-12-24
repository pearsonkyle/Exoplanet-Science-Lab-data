# TOI-1467

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 240968774 | 4 | 2 min | 55,909 | 2458765 to 2460636 |

## TOI-1467 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | folded (SNR 15.8) | — | 0.03599 +0.00120 −0.00123 | 88.23 +0.13 −0.13 | 0.688 +0.030 −0.035 | 22.31 +0.72 −0.72 | 1.585 +0.031 −0.032 | 1296 +88 −87 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 19 transits folded at one period: T0 2459698.48781 ± 0.00137, P 5.9711463 ± 0.0000151 d, 1200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (53 velocities: Gaia RVS, 53): the sets are too coarse for this planet: K < 342.5 m/s, mass < 1.934 M Jup (95%), e held.

![TOI-1467 b folded, TESS](figures/TOI-1467_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1467 b subtracted; 55,629 points over 1871.32 d, white noise 1508 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.27. Listed: 3.154128 d (582.8 ppm, SNR 8.926, 24 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.154128 d | 582.8 | 1.11 | 8.926 | 24 | threshold |
| 6.308257 d | 706.2 | 1.05 | 6.802 | 10 | alias |
| 9.462407 d | 614.9 | 1.21 | 6.092 | 9 | alias |
| 1.647947 d | 191.9 | 2.06 | 5.763 | 49 | candidate |
| 3.290964 d | 232.4 | 2.44 | 5.728 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)
