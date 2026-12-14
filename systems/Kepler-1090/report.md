# Kepler-1090

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008505920 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1090 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 5 | 24 | 0.02484 +0.00116 −0.00113 | 89.84 +0.07 −0.05 | 0.489 +0.117 −0.205 | 169.23 +12.59 −12.84 | 8.066 +0.368 −0.334 | 617 +59 −55 | ok, 5 windows |

**All missions on one line:** 5 times over 3.3 yr; T0 2455898.381679 ± 0.013400, P 198.68538382 ± 7.6e-3 d; χ²ᵣ 2.939, scatter 93.82 min (median error 24 min). No flag.

![O − C of Kepler-1090 b](figures/Kepler-1090_b_oc.svg)

![Kepler-1090 b folded, Kepler](figures/Kepler-1090_b_kepler_fold.svg)

## Kepler-1090 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 33 | folded (SNR 19.9) | — | 0.02182 +0.00090 −0.00098 | 89.36 +0.13 −0.11 | 0.678 +0.063 −0.100 | 60.00 +4.73 −4.03 | 4.101 +0.302 −0.151 | 476 +40 −42 | ok, 33 windows |

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455710.42732 ± 0.00341, P 42.4265063 ± 0.000343 d, 438 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1090 c folded, Kepler](figures/Kepler-1090_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1090 b, Kepler-1090 c subtracted; 64,541 points over 1459.45 d, white noise 316.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.39064 d | 336.1 | 1.78 | 7.579 | 18 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.4σ (173 and 477 ppm): an eclipsing binary at 134.7813 d?) |
| 99.64159 d | 268.3 | 3.94 | 7.498 | 13 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (456 and 133 ppm): an eclipsing binary at 199.2832 d?) |
| 31.10363 d | 265.9 | 1.14 | 7.432 | 13 | threshold |
| 40.46297 d | 202.6 | 2.51 | 7.355 | 33 | unstable (one transit deviates (epoch 35, 3.1σ; another planet's transit or a gap's edge?)) |
| 66.43366 d | 193.2 | 4.42 | 7.177 | 20 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 10.4; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (108 and 285 ppm): an eclipsing binary at 132.8673 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

