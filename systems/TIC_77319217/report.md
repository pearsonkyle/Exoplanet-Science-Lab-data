# TIC 77319217

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 77319217 | 5 | 30 min, 10 min, 3 min | 32,992 | 2458411 to 2461046 |

## TIC 77319217 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | folded (SNR 11.1) | — | 0.02152 +0.00099 −0.00094 | 89.18 +0.54 −0.70 | 0.207 +0.158 −0.135 | 14.21 +0.52 −0.60 | 4.027 +0.139 −0.120 | 463 +44 −39 | ok, 17 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459731.91617 ± 0.00316, P 7.5483943 ± 0.0000314 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 494.8 m/s, mass < 5.374 M Jup (95%), e held.

![TIC 77319217 b folded, TESS](figures/TIC_77319217_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 77319217 b subtracted; 32,797 points over 2634.86 d, white noise 667.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.4411 d | 6061 | 0.546 | 16.94 | 1 |  (1 transit with data) |
| 89.19566 d | 6057 | 0.546 | 16.94 | 1 |  (1 transit with data) |
| 95.8026 d | 4697 | 0.78 | 16.11 | 1 |  (1 transit with data) |
| 20.59079 d | 2342 | 0.489 | 11.43 | 5 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 127, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 5.8σ (3052 and 719 ppm): an eclipsing binary at 41.1816 d?) |
| 26.88084 d | 1302 | 1.67 | 10.29 | 4 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 97, 6.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

