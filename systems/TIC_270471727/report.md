# TIC 270471727

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270471727 | 42 | 30 min, 10 min, 3 min, 2 min | 291,800 | 2458325 to 2461046 |

## TIC 270471727 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 94 | folded (SNR 26.6) | — | 0.02481 +0.00059 −0.00056 | 89.31 +0.44 −0.40 | 0.274 +0.137 −0.171 | 22.65 +0.73 −1.12 | 3.480 +0.051 −0.051 | 616 +29 −27 | ok, 93 windows |

TESS: too shallow to time transit by transit; all 120 transits folded at one period: T0 2459689.07103 ± 0.00305, P 10.4562449 ± 0.0000406 d, 582 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 1188 m/s, mass < 12.38 M Jup (95%), e held.

![TIC 270471727 b folded, TESS](figures/TIC_270471727_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 270471727 b subtracted; 290,364 points over 2720.51 d, white noise 867.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.27497 d | 2045 | 3.56 | 26.51 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 30, 58.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.2σ; odd/even depths differ by 27.4σ (147 and 4247 ppm): an eclipsing binary at 172.5499 d?) |
| 85.30649 d | 1942 | 3.54 | 25.73 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 30, 58.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.1σ; odd/even depths differ by 23.6σ (77 and 3632 ppm): an eclipsing binary at 170.6130 d?) |
| 91.51567 d | 1621 | 3.58 | 24.34 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 60.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.5σ; odd/even depths differ by 19.5σ (310 and 2899 ppm): an eclipsing binary at 183.0313 d?) |
| 69.20098 d | 1575 | 3.55 | 24.3 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 38, 60.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 16.7σ (243 and 2461 ppm): an eclipsing binary at 138.4020 d?) |
| 92.50599 d | 1613 | 3.62 | 23.63 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 60.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.7σ; odd/even depths differ by 20.2σ (124 and 2904 ppm): an eclipsing binary at 185.0120 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

