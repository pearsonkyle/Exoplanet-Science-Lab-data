# K2-168

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437695245 | 2 | 2 min | 25,703 | 2459448 to 2460828 |
| K2 | ktwo205950854 | 1 | 29 min | 2,910 | 2456977 to 2457046 |

## EPIC 205950854 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 8.75) | — | 0.37572 +0.25291 −0.19257 | 86.13 +0.71 −0.75 | 1.344 +0.256 −0.196 | 20.17 +1.72 −1.80 | 0.918 +0.087 −0.095 | 141164 +254014 −107620 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2457014.26060 ± 0.00315, P 8.1122529 ± 0.00128 d, 505 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![EPIC 205950854 c folded, K2](figures/EPIC_205950854_c_k2_fold.svg)

## K2-168 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 7.38) | — | 0.01751 +0.00174 −0.00176 | 89.60 +0.28 −0.43 | 0.197 +0.223 −0.137 | 28.75 +2.54 −1.96 | 4.164 +0.344 −0.483 | 307 +64 −59 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 4 transits folded at one period: T0 2457006.48341 ± 0.00707, P 15.9678713 ± 0.00566 d, 390 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-168 b folded, K2](figures/K2-168_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 205950854 c, K2-168 b subtracted; 25,586 points over 1380.55 d, white noise 2612 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.51. Listed: 13.81642 d (2002 ppm, SNR 10.12, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.81642 d | 2002 | 17.3 | 10.12 | 2 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 98, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 15.05128 d | 1703 | 4.53 | 9.473 | 2 | unstable (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 90, -2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (2491 and 944 ppm): an eclipsing binary at 30.1026 d?) |
| 13.5802 d | 1717 | 3.82 | 9.046 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 101, 3.3σ; another planet's transit or a gap's edge?)) |
| 13.31392 d | 1717 | 3.82 | 9.046 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 103, 3.3σ; another planet's transit or a gap's edge?)) |
| 13.05788 d | 1717 | 3.82 | 9.046 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 105, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 205950854 c, K2-168 b subtracted; 2,770 points over 68.9774 d, white noise 120.4 ppm; periods 0.5 to 34.489 d; the periodogram's noise floor is SNR 4.97. Listed: 33.71408 d (1510 ppm, SNR 16.53, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.71408 d | 1510 | 2.91 | 16.53 | 2 | threshold (single event: one transit carries 62% of the SNR²) |
| 31.70329 d | 1723 | 0.872 | 16.53 | 0 |  (0 transits with data) |
| 19.29273 d | 1807 | 1.61 | 15.74 | 1 | threshold (1 transit with data) |
| 24.61355 d | 1986 | 1.24 | 15.6 | 0 | residue (0 transits with data) |
| 19.65637 d | 1480 | 1.76 | 14.05 | 2 | residue (single event: one transit carries 66% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)
