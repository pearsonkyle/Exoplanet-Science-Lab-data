# K2-200

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 115072772 | 2 | 2 min | 26,883 | 2459553 to 2460799 |
| K2 | ktwo212828909 | 2 | 29 min, 59 s | 99,993 | 2457217 to 2458247 |

## K2-200 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 5.32) | — | — | — | — | — | — | — | not run |
| K2 | 50 | folded (SNR 23.5) | — | 0.01742 +0.00057 −0.00058 | 85.64 +0.25 −0.24 | 0.772 +0.022 −0.025 | 10.16 +0.30 −0.31 | 1.426 +0.042 −0.043 | 304 +20 −20 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.32; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 52 transits folded at one period: T0 2457731.57412 ± 0.00114, P 2.8501094 ± 0.0000109 d, 302 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-200 b folded, K2](figures/K2-200_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-200 b subtracted; 26,749 points over 1245.67 d, white noise 2960 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 5.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.63138 d | 2734 | 2.04 | 8.938 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?)) |
| 23.68402 d | 2734 | 2.04 | 8.938 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?)) |
| 22.80683 d | 2734 | 2.04 | 8.938 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?)) |
| 22.39216 d | 2734 | 2.04 | 8.935 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (3570 and 1590 ppm): an eclipsing binary at 44.7843 d?) |
| 23.23715 d | 2734 | 2.04 | 8.935 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (3570 and 1590 ppm): an eclipsing binary at 46.4743 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-200 b subtracted; 99,628 points over 1029.09 d, white noise 239.8 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.06335 d | 452.5 | 4.87 | 15.9 | 3 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 70.8; odd/even depths differ by 4.7σ; odd/even depths differ by 5.0σ (707 and 370 ppm): an eclipsing binary at 90.1267 d?; odd/even transits offset by 70.9 min (3.4σ): an eccentric eclipsing binary at 90.1267 d?) |
| 31.42265 d | 618 | 1.3 | 11.55 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 7.2σ; another planet's transit or a gap's edge?)) |
| 88.35219 d | 613.8 | 1.65 | 10.86 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ) |
| 35.99596 d | 445.6 | 1.36 | 9.996 | 3 | candidate (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 68.4) |
| 34.55223 d | 430.1 | 1.23 | 9.763 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ) |

![Periodogram, K2](figures/residual_k2.svg)

