# Kepler-1267

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007778767 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1267 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 90 | folded (SNR 14.3) | — | 0.02168 +0.00105 −0.00094 | 88.68 +0.90 −0.98 | 0.483 +0.209 −0.311 | 20.75 +2.57 −3.51 | 4.308 +0.130 −0.112 | 470 +47 −40 | ok, 89 windows |

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455811.12313 ± 0.00378, P 13.0313969 ± 0.000138 d, 409 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1267 b folded, Kepler](figures/Kepler-1267_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1267 b subtracted; 54,782 points over 1238.54 d, white noise 699.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.610895 d | 168.9 | 2.08 | 8.954 | 429 | threshold |
| 5.221866 d | 216.5 | 1.66 | 7.242 | 211 | alias |
| 7.8327 d | 198.8 | 2.25 | 6.262 | 141 | alias |
| 10.44364 d | 251.8 | 1.79 | 6.23 | 109 | alias |
| 1.305449 d | 104.5 | 1.25 | 6.074 | 453 | alias (odd/even depths differ by 3.7σ; odd/even depths differ by 5.2σ (15 and 195 ppm): an eclipsing binary at 2.6109 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

