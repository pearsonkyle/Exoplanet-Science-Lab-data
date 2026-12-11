# K2-35

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363478257 | 3 | 2 min | 47,338 | 2459527 to 2460285 |
| K2 | ktwo201549860 | 1 | 29 min | 3,445 | 2456810 to 2456890 |

## K2-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| K2 | 32 | folded (SNR 11.5) | — | 0.02093 +0.00522 −0.00471 | 87.59 +1.70 −2.11 | 0.457 +0.395 −0.324 | 10.76 +0.61 −0.59 | 1.546 +0.193 −0.591 | 438 +246 −175 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 34 transits folded at one period: T0 2456851.38339 ± 0.00148, P 2.3999640 ± 0.000154 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-35 b folded, K2](figures/K2-35_b_k2_fold.svg)

## K2-35 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| K2 | 14 | folded (SNR 16.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2456851.38108 ± 0.00152, P 5.6103524 ± 0.000369 d, 774 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-35 b, K2-35 c subtracted; 47,180 points over 758.925 d, white noise 8342 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.98447 d | 9337 | 1.21 | 7.882 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 22.66409 d | 6581 | 1.41 | 7.598 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (4810 and 12680 ppm): an eclipsing binary at 45.3282 d?) |
| 23.37261 d | 6533 | 1.21 | 6.978 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?)) |
| 10.38768 d | 4724 | 1 | 6.599 | 6 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?)) |
| 22.31248 d | 5947 | 1.29 | 6.456 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (3353 and 13575 ppm): an eclipsing binary at 44.6250 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-35 b, K2-35 c subtracted; 3,383 points over 79.9292 d, white noise 239.6 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.13393 d | 685.4 | 2.41 | 10.58 | 5 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 20.1) |
| 31.40623 d | 1328 | 1.45 | 10.5 | 1 |  (1 transit with data) |
| 21.21186 d | 949 | 1.25 | 10.34 | 2 | residue (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 1, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 8.5σ (163 and 1742 ppm): an eclipsing binary at 42.4237 d?) |
| 16.18376 d | 924.2 | 1.61 | 9.579 | 2 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.9σ (559 and 1284 ppm): an eclipsing binary at 32.3675 d?) |
| 13.36827 d | 765 | 1.39 | 9.298 | 3 | residue (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.7σ (354 and 1298 ppm): an eclipsing binary at 26.7365 d?) |

![Periodogram, K2](figures/residual_k2.svg)

