# Kepler-1918

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006779726 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1918 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 25 | folded (SNR 13.6) | — | 0.02344 +0.00152 −0.00139 | 89.44 +0.34 −0.29 | 0.627 +0.155 −0.324 | 63.15 +13.02 −11.53 | 4.660 +0.214 −0.350 | 549 +74 −63 | ok, 25 windows |

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455806.92327 ± 0.00416, P 47.0563145 ± 0.000547 d, 461 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1918 b folded, Kepler](figures/Kepler-1918_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1918 b subtracted; 54,753 points over 1238.54 d, white noise 457.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.48014 d | 394.8 | 2.31 | 8.395 | 27 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 2, 10.7σ; another planet's transit or a gap's edge?)) |
| 89.87489 d | 516.8 | 2.99 | 8.226 | 12 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 9.8σ; another planet's transit or a gap's edge?)) |
| 9.044031 d | 74.57 | 11.5 | 7.944 | 129 | threshold (one transit deviates (epoch 54, 8.2σ; another planet's transit or a gap's edge?)) |
| 44.93781 d | 249.8 | 4.37 | 6.927 | 24 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 2, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.3σ (148 and 383 ppm): an eclipsing binary at 89.8756 d?) |
| 31.33877 d | 426.3 | 0.978 | 6.66 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

