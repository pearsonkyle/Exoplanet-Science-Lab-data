# TIC 423703298

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 423703298 | 3 | 30 min, 10 min, 3 min | 26,724 | 2458386 to 2460988 |

## TIC 423703298 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 14.3) | — | — | — | — | — | — | — | no posterior, 23 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2459686.13478 ± 0.00138, P 4.0370788 ± 0.00000744 d, 1440 ppm in the fold.

TESS fit: The sampler stopped (max calls reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 423703298 b subtracted; 26,557 points over 2602.27 d, white noise 1282 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 3350. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.38834 d | 298600 | 2.04 | 1231 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1429716.9; odd/even depths differ by 917.3σ; odd/even depths differ by 929.7σ (5183 and 475941 ppm): an eclipsing binary at 54.7767 d?; secondary eclipse at phase 0.505, 51464 ppm (SNR 249.3): the planet's dayside, or an eclipsing binary) |
| 40.59432 d | 604200 | 0.658 | 1081 | 2 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 62, 290.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 378.1σ; odd/even depths differ by 395.7σ (429976 and 881604 ppm): an eclipsing binary at 81.1886 d?) |
| 42.00965 d | 469700 | 0.729 | 897.6 | 2 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 61, 320.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 425.4σ; odd/even depths differ by 445.8σ (754570 and 274750 ppm): an eclipsing binary at 84.0193 d?) |
| 41.35514 d | 296700 | 1.72 | 846 | 2 | threshold (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 62, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 480.7σ (310452 and 757299 ppm): an eclipsing binary at 82.7103 d?) |
| 0.5749699 d | 12910 | 0.818 | 243.6 | 132 | alias (inconsistent depths: χ²/dof 27193.7; odd/even depths differ by 199.2σ; odd/even depths differ by 178.3σ (22656 and 3751 ppm): an eclipsing binary at 1.1499 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

