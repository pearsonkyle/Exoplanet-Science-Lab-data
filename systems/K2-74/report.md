# K2-74

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 251018878 | 1 | 2 min | 15,730 | 2460804 to 2460829 |
| K2 | ktwo206268299 | 1 | 29 min | 2,937 | 2456978 to 2457046 |

## K2-74 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 10.2) | — | 0.03044 +0.00112 −0.00102 | 89.62 +0.27 −0.33 | 0.195 +0.170 −0.136 | 29.50 +1.49 −1.57 | 5.076 +0.321 −0.278 | 927 +69 −61 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 4 transits folded at one period: T0 2457017.64603 ± 0.00632, P 19.6956245 ± 0.0063 d, 601 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-74 b folded, K2](figures/K2-74_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-74 b subtracted; 15,658 points over 24.7635 d, white noise 3479 ppm; periods 0.5 to 12.382 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.04551 d | 2705 | 1.17 | 5.448 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 9.167621 d | 1114 | 4.1 | 5.444 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 10.57275 d | 1893 | 1.43 | 5.212 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 1.922358 d | 978.8 | 1.5 | 5.079 | 10 | candidate |
| 11.61586 d | 1211 | 4.44 | 4.963 | 2 | alias (single event: one transit carries 87% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-74 b subtracted; 2,838 points over 68.4056 d, white noise 140.3 ppm; periods 0.5 to 34.203 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.12407 d | 1588 | 9.95 | 27.08 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.8σ; odd/even depths differ by 24.9σ (117 and 3046 ppm): an eclipsing binary at 68.2481 d?) |
| 26.53265 d | 4426 | 1.59 | 25.09 | 1 |  (1 transit with data) |
| 26.86203 d | 1256 | 9.19 | 24.15 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.8σ; odd/even depths differ by 16.5σ (103 and 1884 ppm): an eclipsing binary at 53.7241 d?) |
| 18.74058 d | 1189 | 8.15 | 22.01 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 22.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.9σ; odd/even depths differ by 22.7σ (-6 and 2359 ppm): an eclipsing binary at 37.4812 d?) |
| 20.99425 d | 1034 | 7.8 | 21.89 | 4 | residue (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 274.3; odd/even depths differ by 21.6σ; odd/even depths differ by 21.7σ (25 and 2051 ppm): an eclipsing binary at 41.9885 d?) |

![Periodogram, K2](figures/residual_k2.svg)
