# Kepler-1202

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008561231 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1202 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 44 | folded (SNR 17.4) | — | 0.02237 +0.00088 −0.00081 | 89.45 +0.35 −0.40 | 0.370 +0.192 −0.224 | 38.43 +2.58 −4.20 | 5.424 +0.146 −0.118 | 500 +40 −35 | ok, 44 windows |

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455681.31244 ± 0.00427, P 28.6853885 ± 0.000291 d, 483 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1202 b folded, Kepler](figures/Kepler-1202_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1202 b subtracted; 64,575 points over 1459.45 d, white noise 508.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.00622 d | 543.8 | 1.32 | 6.952 | 14 | candidate |
| 62.59848 d | 316.8 | 2.69 | 5.816 | 21 | candidate |
| 2.10606 d | 120 | 0.605 | 5.694 | 0 |  (0 transits with data) |
| 14.51954 d | 210.1 | 1.24 | 5.472 | 47 | candidate |
| 6.947235 d | 157.2 | 1.05 | 5.362 | 66 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

