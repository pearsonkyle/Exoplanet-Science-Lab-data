# Kepler-1162

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164522726 | 3 | 2 min | 47,239 | 2460480 to 2460559 |
| Kepler | kplr009071593 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1162 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.35) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 15.9) | — | 0.01926 +0.00061 −0.00070 | 89.77 +0.16 −0.20 | 0.192 +0.155 −0.133 | 47.34 +1.53 −1.83 | 5.226 +0.125 −0.140 | 371 +24 −27 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455680.29564 ± 0.00466, P 32.5633678 ± 0.000361 d, 365 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1162 b folded, Kepler](figures/Kepler-1162_b_kepler_fold.svg)

## Kepler-1162 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 7.74) | — | 0.01633 +0.00113 −0.00118 | 89.58 +0.15 −0.11 | 0.544 +0.112 −0.175 | 74.24 +6.05 −4.94 | 5.235 +0.289 −0.387 | 267 +38 −37 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455693.16349 ± 0.0073, P 59.2842293 ± 0.00103 d, 242 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1162 c folded, Kepler](figures/Kepler-1162_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1162 b, Kepler-1162 c subtracted; 46,938 points over 79.3175 d, white noise 70720 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.77317 d | 57660 | 2.68 | 10.97 | 3 | unstable (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 1, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 7.4σ (129961 and 37347 ppm): an eclipsing binary at 67.5463 d?) |
| 32.33907 d | 131200 | 1.92 | 10.54 | 2 | residue (single event: one transit carries 100% of the SNR²) |
| 17.11619 d | 32830 | 4.44 | 9.801 | 4 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 33.9; odd/even depths differ by 4.7σ; odd/even depths differ by 4.2σ (8232 and 41603 ppm): an eclipsing binary at 34.2324 d?) |
| 16.88551 d | 44260 | 2.71 | 9.658 | 4 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 27.3; odd/even depths differ by 5.3σ; odd/even depths differ by 4.6σ (7560 and 57383 ppm): an eclipsing binary at 33.7710 d?) |
| 16.52524 d | 34120 | 4 | 9.457 | 4 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 39.3; odd/even depths differ by 5.0σ; odd/even depths differ by 4.4σ (7885 and 44384 ppm): an eclipsing binary at 33.0505 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1162 b, Kepler-1162 c subtracted; 64,561 points over 1459.45 d, white noise 443.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.92263 d | 228.7 | 0.901 | 5.95 | 0 |  (0 transits with data) |
| 12.54616 d | 232.5 | 0.902 | 5.818 | 0 |  (0 transits with data) |
| 29.83118 d | 269.7 | 1.23 | 5.74 | 24 | alias |
| 8.855081 d | 198.2 | 0.644 | 5.642 | 0 |  (0 transits with data) |
| 5.675303 d | 114.7 | 1.22 | 5.553 | 106 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

