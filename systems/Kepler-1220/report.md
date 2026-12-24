# Kepler-1220

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272944301 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr007382313 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1220 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 0.78) | — | — | — | — | — | — | — | not run |
| Kepler | 183 | folded (SNR 14.5) | — | 0.01291 +0.00063 −0.00055 | 88.57 +0.95 −1.09 | 0.418 +0.217 −0.267 | 16.55 +1.62 −2.23 | 3.127 +0.122 −0.118 | 167 +17 −14 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455693.93672 ± 0.00253, P 7.4269468 ± 0.0000446 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1220 b folded, Kepler](figures/Kepler-1220_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1220 b subtracted; 36,405 points over 52.654 d, white noise 30920 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 1.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.418808 d | 24970 | 2.15 | 12.35 | 36 | variability |
| 0.7088461 d | 16340 | 2.77 | 11.8 | 73 | variability (odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (21539 and 11462 ppm): an eclipsing binary at 1.4177 d?) |
| 4.255596 d | 30020 | 1.9 | 8.124 | 11 | alias (secondary eclipse at phase 0.674, 86% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 2.127707 d | 19870 | 2.27 | 8.013 | 25 | alias (secondary eclipse at phase 0.348, 95% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 2.835967 d | 22490 | 2.99 | 7.984 | 19 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1220 b subtracted; 64,587 points over 1459.45 d, white noise 318.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.97903 d | 213.1 | 5.01 | 7.091 | 15 | candidate (one transit deviates (epoch 15, 5.5σ; another planet's transit or a gap's edge?); odd/even transits offset by -162.6 min (3.2σ): an eccentric eclipsing binary at 185.9581 d?) |
| 27.54488 d | 123 | 3.94 | 6.548 | 49 | candidate |
| 13.7726 d | 82.05 | 3.56 | 5.863 | 98 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (40 and 129 ppm): an eclipsing binary at 27.5452 d?) |
| 6.885708 d | 53.48 | 3.42 | 5.279 | 197 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (85 and 24 ppm): an eclipsing binary at 13.7714 d?) |
| 5.927901 d | 51.3 | 3 | 5.093 | 225 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
