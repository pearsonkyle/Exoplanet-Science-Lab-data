# Kepler-1094

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003120355 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1094 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 19 | folded (SNR 14.5) | — | 0.02104 +0.00124 −0.00106 | 89.58 +0.27 −0.32 | 0.513 +0.217 −0.308 | 69.79 +9.58 −13.56 | 7.521 +0.286 −0.242 | 443 +54 −43 | ok, 18 windows |

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455675.37243 ± 0.00575, P 78.1001127 ± 0.00107 d, 428 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1094 b folded, Kepler](figures/Kepler-1094_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1094 b subtracted; 64,614 points over 1459.45 d, white noise 421.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.44987 d | 225.3 | 0.827 | 5.897 | 0 |  (0 transits with data) |
| 57.58092 d | 223.5 | 2.94 | 5.868 | 24 | candidate |
| 30.54549 d | 222.6 | 1.52 | 5.629 | 43 | candidate |
| 10.2657 d | 87.88 | 3.59 | 5.629 | 123 | candidate |
| 18.38432 d | 171.7 | 1.51 | 5.462 | 70 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

