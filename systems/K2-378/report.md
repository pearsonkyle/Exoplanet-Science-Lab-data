# K2-378

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 741119 | 1 | 2 min | 11,423 | 2460775 to 2460799 |
| K2 | ktwo212575828 | 2 | 29 min, 59 s | 99,474 | 2457217 to 2458247 |

## K2-378 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| K2 | 70 | folded (SNR 21.3) | — | 0.03483 +0.00172 −0.00179 | 86.97 +1.63 −1.52 | 0.511 +0.159 −0.247 | 9.63 +1.06 −1.27 | 1.481 +0.044 −0.045 | 1213 +123 −121 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 72 transits folded at one period: T0 2457732.93715 ± 0.00124, P 2.0603447 ± 0.00000861 d, 1290 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-378 b folded, K2](figures/K2-378_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-378 b subtracted; 11,347 points over 23.711 d, white noise 34030 ppm; periods 0.5 to 10.732 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.307455 d | 14500 | 0.516 | 4.922 | 11 | candidate |
| 1.25394 d | 5726 | 2.9 | 4.816 | 12 | candidate |
| 1.425961 d | 14260 | 0.502 | 4.778 | 11 | candidate |
| 1.564572 d | 11420 | 0.783 | 4.777 | 11 | candidate |
| 1.343139 d | 13650 | 0.446 | 4.684 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-378 b subtracted; 99,039 points over 1029.08 d, white noise 1576 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.5526 d | 6953 | 0.845 | 19.3 | 2 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 29, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even transits offset by -11.8 min (10.1σ): an eccentric eclipsing binary at 69.1052 d?) |
| 29.21988 d | 5916 | 0.971 | 17.86 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 34, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 3.9σ (4381 and 6996 ppm): an eclipsing binary at 58.4398 d?) |
| 25.50438 d | 6177 | 0.717 | 16.82 | 2 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 39, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ) |
| 91.19003 d | 3125 | 3.76 | 14.83 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 23.27857 d | 4413 | 0.806 | 14.32 | 3 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 88.6; odd/even depths differ by 11.6σ; odd/even depths differ by 14.3σ (8511 and 66 ppm): an eclipsing binary at 46.5571 d?) |

![Periodogram, K2](figures/residual_k2.svg)

