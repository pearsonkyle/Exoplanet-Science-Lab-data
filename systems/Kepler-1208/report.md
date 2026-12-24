# Kepler-1208

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008495415 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1208 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 104 | folded (SNR 16) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 112 transits folded at one period: T0 2455808.80056 ± 0.00137, P 11.0851263 ± 0.0000424 d, 655 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1208 b subtracted; 54,799 points over 1238.54 d, white noise 651.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Listed: 2.237182 d (387.8 ppm, SNR 20.56, 493 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.237182 d | 387.8 | 1.53 | 20.56 | 493 | threshold (odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (277 and 500 ppm): an eclipsing binary at 4.4744 d?) |
| 4.474368 d | 513.2 | 1.45 | 18.71 | 235 | alias (secondary eclipse at phase 0.500, 54% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 1.118582 d | 200.7 | 1.43 | 14.54 | 904 | alias (odd/even depths differ by 13.4σ; odd/even depths differ by 13.9σ (10 and 394 ppm): an eclipsing binary at 2.2372 d?) |
| 8.948684 d | 548.9 | 1.42 | 14.04 | 111 | alias (secondary eclipse at phase 0.500, 88% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 6.711574 d | 405.9 | 1.53 | 12.28 | 161 | alias (odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (271 and 543 ppm): an eclipsing binary at 13.4231 d?; secondary eclipse at phase 0.333, 92% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
