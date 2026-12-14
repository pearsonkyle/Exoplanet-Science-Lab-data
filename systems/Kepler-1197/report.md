# Kepler-1197

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63004645 | 2 | 2 min | 36,203 | 2460507 to 2460559 |
| Kepler | kplr007033233 | 18 | 29 min, 59 s | 214,787 | 2454965 to 2456424 |

## Kepler-1197 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 536 | folded (SNR 20.5) | — | 0.01506 +0.00127 −0.00121 | 87.14 +1.94 −1.10 | 0.428 +0.167 −0.289 | 8.61 +0.18 −0.17 | 1.661 +0.152 −0.172 | 227 +40 −35 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 574 transits folded at one period: T0 2455695.24671 ± 0.000948, P 2.0323184 ± 0.00000457 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1197 b folded, Kepler](figures/Kepler-1197_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1197 b subtracted; 36,042 points over 52.6537 d, white noise 20270 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.093477 d | 9746 | 0.406 | 5.301 | 16 | candidate |
| 0.5891685 d | 5092 | 0.232 | 4.855 | 86 | candidate |
| 3.828617 d | 4879 | 1.48 | 4.802 | 14 | candidate |
| 1.814791 d | 8637 | 0.238 | 4.765 | 28 | candidate |
| 1.913619 d | 6768 | 0.407 | 4.7 | 26 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1197 b subtracted; 214,009 points over 1459.46 d, white noise 347.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.2801 d | 136 | 7.38 | 10.67 | 62 | threshold (inconsistent depths: χ²/dof 3.0; secondary eclipse at phase 0.109, 69% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 36.56548 d | 185 | 6.28 | 8.966 | 29 | alias (inconsistent depths: χ²/dof 2.8) |
| 9.139865 d | 71.59 | 7.52 | 8.055 | 124 | alias (inconsistent depths: χ²/dof 2.2; odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (11 and 135 ppm): an eclipsing binary at 18.2797 d?) |
| 1.826496 d | 36.92 | 5.64 | 7.809 | 607 | threshold (inconsistent depths: χ²/dof 2.0) |
| 1.076888 d | 28.02 | 5.64 | 7.731 | 1027 | threshold (inconsistent depths: χ²/dof 1.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

