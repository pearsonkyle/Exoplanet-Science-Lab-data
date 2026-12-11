# K2-343

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197246627 | 4 | 2 min | 62,534 | 2459500 to 2460286 |
| K2 | ktwo212072539 | 3 | 29 min, 59 s | 188,840 | 2457140 to 2458302 |

## K2-343 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 4.74) | — | — | — | — | — | — | — | not run |
| K2 | 67 | folded (SNR 18) | — | 0.03486 +0.00096 −0.00101 | 89.30 +0.46 −0.48 | 0.175 +0.116 −0.114 | 14.24 +0.28 −0.28 | 1.520 +0.029 −0.032 | 1215 +68 −69 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.74; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 76 transits folded at one period: T0 2457721.05621 ± 0.00122, P 2.7871808 ± 0.0000101 d, 1140 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-343 b folded, K2](figures/K2-343_b_k2_fold.svg)

## K2-343 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| K2 | 26 | folded (SNR 18) | — | 0.04552 +0.00111 −0.00113 | 89.76 +0.17 −0.22 | 0.116 +0.102 −0.084 | 27.63 +0.50 −0.56 | 2.198 +0.042 −0.039 | 2072 +102 −102 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 28 transits folded at one period: T0 2457720.39745 ± 0.00186, P 7.6770004 ± 0.0000425 d, 1780 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-343 c folded, K2](figures/K2-343_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-343 b, K2-343 c subtracted; 62,320 points over 785.185 d, white noise 16010 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.358256 d | 4625 | 0.731 | 6.094 | 26 | candidate |
| 10.83124 d | 4794 | 2 | 6.054 | 9 | candidate |
| 27.40575 d | 10070 | 1.47 | 5.851 | 3 | alias |
| 28.3462 d | 6200 | 3.23 | 5.643 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 5.934864 d | 5161 | 0.863 | 5.44 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-343 b, K2-343 c subtracted; 188,073 points over 1162.53 d, white noise 2282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.29. Listed: 55.68754 d (5768 ppm, SNR 26.13, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.68754 d | 5768 | 3.08 | 26.13 | 3 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, -9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 10.2σ (6889 and 1288 ppm): an eclipsing binary at 111.3751 d?) |
| 80.01476 d | 5590 | 2.95 | 20.89 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, -9.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6960 and 3960 ppm): an eclipsing binary at 160.0295 d?) |
| 78.02568 d | 3765 | 5.07 | 20.58 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, 5.8σ; another planet's transit or a gap's edge?)) |
| 48.08538 d | 5592 | 2.27 | 19.97 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 23, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 9.3σ (2925 and 8123 ppm): an eclipsing binary at 96.1708 d?) |
| 44.75194 d | 3229 | 2.43 | 17.48 | 5 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 63.0; odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (2070 and 5110 ppm): an eclipsing binary at 89.5039 d?) |

![Periodogram, K2](figures/residual_k2.svg)

