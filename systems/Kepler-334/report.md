# Kepler-334

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394479 | 12 | 30 min, 10 min, 2 min | 86,016 | 2458683 to 2460559 |
| Kepler | kplr010130039 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Kepler-334 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 27) | — | 0.00914 +0.00029 −0.00025 | 89.37 +0.42 −0.57 | 0.143 +0.124 −0.096 | 13.07 +0.27 −0.31 | 3.180 +0.065 −0.059 | 83 +5 −4 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 248 transits folded at one period: T0 2455686.57741 ± 0.00283, P 5.4703468 ± 0.0000364 d, 88.7 ppm in the fold.

Kepler fit: 114 of 228 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-334 b folded, Kepler](figures/Kepler-334_b_kepler_fold.svg)

## Kepler-334 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.32) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 32.4) | — | 0.01200 +0.00023 −0.00023 | 89.53 +0.30 −0.31 | 0.192 +0.118 −0.120 | 23.39 +0.50 −0.66 | 4.125 +0.062 −0.044 | 144 +6 −6 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 109 transits folded at one period: T0 2455694.16446 ± 0.00371, P 12.7579939 ± 0.000111 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-334 c folded, Kepler](figures/Kepler-334_c_kepler_fold.svg)

## Kepler-334 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 20.2) | — | 0.01382 +0.00045 −0.00043 | 88.67 +0.07 −0.06 | 0.853 +0.014 −0.017 | 36.71 +1.31 −1.18 | 2.861 +0.091 −0.083 | 191 +13 −12 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455681.32551 ± 0.00246, P 25.0984702 ± 0.000145 d, 154 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-334 d folded, Kepler](figures/Kepler-334_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-334 b, Kepler-334 c, Kepler-334 d subtracted; 85,521 points over 1875.84 d, white noise 2442 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.48158 d | 9366 | 4.91 | 31.42 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 37.4σ; another planet's transit or a gap's edge?)) |
| 69.00159 d | 9396 | 4.52 | 29.86 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 37.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.3σ; odd/even depths differ by 44.5σ (31950 and 766 ppm): an eclipsing binary at 138.0032 d?) |
| 63.86159 d | 7133 | 4.52 | 27.45 | 5 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 541.7; odd/even depths differ by 24.5σ; odd/even depths differ by 24.6σ (1775 and 14717 ppm): an eclipsing binary at 127.7232 d?) |
| 94.09307 d | 7356 | 4.52 | 26.56 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 41.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.6σ; odd/even depths differ by 10.6σ (8978 and 2052 ppm): an eclipsing binary at 188.1861 d?) |
| 70.27811 d | 5610 | 5.8 | 26.32 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 41.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.1σ; odd/even depths differ by 16.0σ (8492 and 1568 ppm): an eclipsing binary at 140.5562 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-334 b, Kepler-334 c, Kepler-334 d subtracted; 678,356 points over 1470.43 d, white noise 92.89 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.145883 d | 56.25 | 0.553 | 9.772 | 140 | threshold |
| 96.11008 d | 87.4 | 4.92 | 7.994 | 13 | threshold |
| 1.572941 d | 32.92 | 0.521 | 7.827 | 273 | alias (odd/even depths differ by 4.6σ; odd/even depths differ by 5.7σ (10 and 58 ppm): an eclipsing binary at 3.1459 d?) |
| 1.479917 d | 6.041 | 8.89 | 6.35 | 860 | alias (inconsistent depths: χ²/dof 1.4) |
| 0.7864681 d | 13.45 | 0.978 | 6.21 | 559 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 3.3σ; odd/even depths differ by 4.3σ (5 and 23 ppm): an eclipsing binary at 1.5729 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

