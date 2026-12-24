# K2-389

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9030096 | 5 | 30 min, 10 min, 2 min | 44,997 | 2458354 to 2460828 |
| K2 | ktwo245991048 | 1 | 29 min | 3,033 | 2457739 to 2457817 |

## K2-389 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | folded (SNR 7.69) | — | 0.02405 +0.00205 −0.00227 | 87.50 +0.47 −0.33 | 0.707 +0.072 −0.122 | 16.13 +0.70 −0.66 | 3.020 +0.368 −0.275 | 579 +103 −104 | ok, 11 windows |
| K2 | 9 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 17 transits folded at one period: T0 2459588.13564 ± 0.00405, P 8.5831631 ± 0.0000487 d, 564 ppm in the fold.

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-389 b folded, TESS](figures/K2-389_b_tess_fold.svg)

## K2-389 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 5.18) | — | — | — | — | — | — | — | not run |
| K2 | 3 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.18; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-389 b, K2-389 c subtracted; 44,776 points over 2474.02 d, white noise 1756 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 14.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.51512 d | 2335 | 3.27 | 13.77 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 57, -4.7σ; another planet's transit or a gap's edge?)) |
| 61.84017 d | 2335 | 3.27 | 13.77 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 39, -4.7σ; another planet's transit or a gap's edge?)) |
| 41.22678 d | 2335 | 3.27 | 13.77 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 59, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (1176 and 3366 ppm): an eclipsing binary at 82.4536 d?) |
| 39.52412 d | 2283 | 2.54 | 13.25 | 2 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 27, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.3σ (3652 and 1137 ppm): an eclipsing binary at 79.0482 d?) |
| 55.29472 d | 2045 | 3 | 12.64 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-389 b, K2-389 c subtracted; 2,877 points over 78.2127 d, white noise 180.7 ppm; periods 0.5 to 39.106 d; the periodogram's noise floor is SNR 22.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.72721 d | 50790 | 2.78 | 171.8 | 1 | residue (1 transit with data) |
| 35.43065 d | 51630 | 4.11 | 160.7 | 1 | untested (1 transit with data) |
| 33.70789 d | 53410 | 2.76 | 160.4 | 1 | threshold (1 transit with data; odd/even depths differ by 93.7σ (432 and 54458 ppm): an eclipsing binary at 67.4158 d?) |
| 24.2473 d | 57960 | 1.85 | 155.9 | 1 | alias (1 transit with data) |
| 23.73489 d | 56720 | 2.07 | 152.5 | 1 | threshold (1 transit with data; secondary eclipse at phase 0.972, 5592 ppm (SNR 50.3): the planet's dayside, or an eclipsing binary) |

![Periodogram, K2](figures/residual_k2.svg)
