# Kepler-1410

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003642335 | 16 | 29 min, 59 s | 148,715 | 2455003 to 2456424 |

## Kepler-1410 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 22 | folded (SNR 10.4) | — | 0.02241 +0.00120 −0.00132 | 89.67 +0.10 −0.07 | 0.544 +0.090 −0.141 | 94.15 +5.93 −5.06 | 4.273 +0.198 −0.190 | 502 +55 −57 | ok, 22 windows |

Kepler: too shallow to time transit by transit; all 24 transits folded at one period: T0 2455742.68039 ± 0.00441, P 60.8659231 ± 0.000655 d, 458 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1410 b folded, Kepler](figures/Kepler-1410_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1410 b subtracted; 148,269 points over 1421.19 d, white noise 550 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6726542 d | 38.77 | 5.56 | 9.008 | 1842 | threshold |
| 80.04599 d | 742.8 | 1.49 | 8.33 | 16 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 12, 11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (360 and 1067 ppm): an eclipsing binary at 160.0920 d?) |
| 92.12325 d | 788.6 | 1.56 | 8.05 | 12 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 17.0) |
| 62.53987 d | 519.3 | 2.16 | 7.529 | 18 | unstable (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 16, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (300 and 773 ppm): an eclipsing binary at 125.0797 d?) |
| 57.4782 d | 533.3 | 1.63 | 7.35 | 22 | unstable (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 17, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (776 and 282 ppm): an eclipsing binary at 114.9564 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

