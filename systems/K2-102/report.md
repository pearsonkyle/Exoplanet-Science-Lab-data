# K2-102

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175262071 | 5 | 2 min, 3 min | 63,576 | 2459500 to 2461062 |
| K2 | ktwo211970147 | 3 | 29 min, 59 s | 189,882 | 2457140 to 2458302 |

## K2-102 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| K2 | 21 | folded (SNR 9.52) | — | 0.01740 +0.00043 −0.00064 | 89.12 +0.45 −0.28 | 0.396 +0.113 −0.194 | 25.82 +1.18 −1.24 | 2.750 +0.124 −0.125 | 303 +15 −22 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 23 transits folded at one period: T0 2457724.66954 ± 0.0021, P 9.9181256 ± 0.0000619 d, 298 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-102 b folded, K2](figures/K2-102_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-102 b subtracted; 63,338 points over 1561.85 d, white noise 4149 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.48307 d | 2972 | 3.28 | 7.169 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 26.50926 d | 1776 | 3.53 | 6.753 | 4 | candidate |
| 13.14554 d | 2961 | 3.28 | 6.523 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 6.097461 d | 1628 | 0.758 | 5.95 | 15 | candidate |
| 4.815946 d | 742.9 | 2.37 | 5.793 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-102 b subtracted; 189,145 points over 1162.73 d, white noise 323.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.61244 d | 9618 | 1.85 | 68.95 | 1 | threshold (1 transit with data; odd/even depths differ by 38.8σ (323 and 9598 ppm): an eclipsing binary at 137.2249 d?) |
| 94.80956 d | 9551 | 1.89 | 68.54 | 1 | alias (1 transit with data; odd/even depths differ by 40.6σ (663 and 9544 ppm): an eclipsing binary at 189.6191 d?) |
| 97.7451 d | 9543 | 1.91 | 68.45 | 1 | alias (1 transit with data; odd/even depths differ by 32.6σ (664 and 9541 ppm): an eclipsing binary at 195.4902 d?) |
| 67.71301 d | 6502 | 1.56 | 58.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -32.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.4σ; odd/even depths differ by 44.5σ (9859 and 701 ppm): an eclipsing binary at 135.4260 d?) |
| 48.10604 d | 4321 | 1.51 | 47.4 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 38.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ (4655 and 870 ppm): an eclipsing binary at 96.2121 d?) |

![Periodogram, K2](figures/residual_k2.svg)

