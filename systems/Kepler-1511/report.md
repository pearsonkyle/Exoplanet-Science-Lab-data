# Kepler-1511

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158725179 | 10 | 30 min, 2 min, 10 min, 3 min | 139,309 | 2458683 to 2460533 |
| Kepler | kplr007517261 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1511 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | folded (SNR 8.87) | — | 0.01076 +0.00059 −0.00059 | 88.11 +0.38 −0.33 | 0.591 +0.073 −0.098 | 17.89 +1.02 −1.03 | 8.156 +0.375 −0.344 | 116 +13 −12 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455720.14481 ± 0.00873, P 23.2376636 ± 0.000495 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1511 b folded, Kepler](figures/Kepler-1511_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1511 b subtracted; 138,727 points over 1849.77 d, white noise 7266 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.43645 d | 17440 | 2.44 | 16.94 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 29, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.4σ (25223 and 7533 ppm): an eclipsing binary at 126.8729 d?) |
| 68.13523 d | 11550 | 2.46 | 14.38 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 27, 27.9σ; another planet's transit or a gap's edge?)) |
| 76.65276 d | 10390 | 2.9 | 14.21 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 24, 28.3σ; another planet's transit or a gap's edge?)) |
| 73.55373 d | 8305 | 2.84 | 11.04 | 3 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 25, 22.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.7σ; odd/even depths differ by 23.7σ (58153 and 1929 ppm): an eclipsing binary at 147.1075 d?) |
| 32.33624 d | 4654 | 2.68 | 9.699 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 57, 30.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (7713 and 1023 ppm): an eclipsing binary at 64.6725 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1511 b subtracted; 62,966 points over 1421.2 d, white noise 147 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.058686 d | 57.81 | 12 | 22.47 | 650 | threshold (secondary eclipse at phase 0.524, 36% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 1.029309 d | 38.29 | 11.8 | 20.92 | 1299 | alias (odd/even depths differ by 10.8σ; odd/even depths differ by 10.0σ (22 and 58 ppm): an eclipsing binary at 2.0586 d?; odd/even transits offset by 161.2 min (6.3σ): an eccentric eclipsing binary at 2.0586 d?) |
| 4.117369 d | 55.99 | 12.6 | 15.96 | 329 | alias (secondary eclipse at phase 0.490, 98% of the transit's depth (SNR 15.4): a companion that bright is a star (eclipsing binary)) |
| 6.17569 d | 62.74 | 11.1 | 13.66 | 217 | alias (secondary eclipse at phase 0.664, 94% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 0.6874397 d | 25.33 | 6.29 | 12.59 | 1910 | alias (one transit deviates (epoch 840, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

