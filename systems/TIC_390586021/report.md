# TIC 390586021

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 390586021 | 4 | 30 min, 10 min, 3 min | 25,429 | 2458571 to 2461152 |

## TIC 390586021 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | folded (SNR 15.2) | — | 0.04000 +0.00098 −0.00097 | 89.27 +0.51 −0.77 | 0.126 +0.126 −0.088 | 9.78 +0.31 −0.39 | 2.207 +0.071 −0.061 | 1600 +80 −77 | ok, 34 windows |

TESS: too shallow to time transit by transit; all 37 transits folded at one period: T0 2459861.57751 ± 0.00175, P 2.7470317 ± 0.00000647 d, 1040 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 1166 m/s, mass < 5.32 M Jup (95%), e held.

![TIC 390586021 b folded, TESS](figures/TIC_390586021_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 390586021 b subtracted; 25,214 points over 2580.23 d, white noise 1161 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.52014 d | 61920 | 0.468 | 76.53 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 100, 102.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 121.2σ) |
| 47.94136 d | 58460 | 0.497 | 75.04 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 53, 107.1σ; another planet's transit or a gap's edge?)) |
| 58.76683 d | 58460 | 0.497 | 75.04 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 43, 107.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 124.6σ) |
| 53.58152 d | 58440 | 0.497 | 75 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, 107.3σ; another planet's transit or a gap's edge?)) |
| 55.2052 d | 58370 | 0.497 | 74.9 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 46, 107.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 125.1σ) |

![Periodogram, TESS](figures/residual_tess.svg)

