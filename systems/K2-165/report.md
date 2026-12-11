# K2-165

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149969625 | 2 | 2 min | 26,253 | 2459554 to 2460799 |
| K2 | ktwo201528828 | 1 | 29 min | 2,404 | 2457583 to 2457652 |

## K2-165 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| K2 | 22 | folded (SNR 8.15) | — | 0.26511 +0.17235 −0.15964 | 78.26 +2.38 −2.78 | 1.766 +0.427 −0.352 | 8.72 +0.50 −0.34 | 0.000 +0.000 −0.000 | 70281 +121088 −59158 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 29 transits folded at one period: T0 2457617.47415 ± 0.00128, P 2.3638065 ± 0.000152 d, 410 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-165 b folded, K2](figures/K2-165_b_k2_fold.svg)

## K2-165 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| K2 | 11 | not recovered (fold SNR 6.98) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.98; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-165 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 35.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2457614.81450 ± 0.00292, P 14.0711143 ± 0.00206 d, 4870 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-165 b, K2-165 c, K2-165 d, TOI-5178.01 subtracted; 25,596 points over 1245.27 d, white noise 1608 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.657081 d | 606.7 | 3.46 | 6.522 | 5 | candidate (single event: one transit carries 57% of the SNR²) |
| 6.458295 d | 801.5 | 1.24 | 6.32 | 6 | candidate |
| 5.783137 d | 484.9 | 3.28 | 6.061 | 6 | candidate (single event: one transit carries 67% of the SNR²) |
| 8.916602 d | 688.3 | 3.14 | 5.928 | 3 | alias (single event: one transit carries 78% of the SNR²) |
| 0.5846169 d | 456.9 | 0.326 | 5.897 | 61 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-165 b, K2-165 c, K2-165 d, TOI-5178.01 subtracted; 2,292 points over 69.0389 d, white noise 132.4 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 59.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.000201 d | 11990 | 0.741 | 141.4 | 0 | residue (0 transits with data) |
| 17.48629 d | 13050 | 2.52 | 139.7 | 2 | residue (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 2, 35.5σ; another planet's transit or a gap's edge?)) |
| 5.880683 d | 14940 | 0.76 | 131.3 | 0 | residue (0 transits with data) |
| 5.770583 d | 11810 | 0.696 | 130 | 0 |  (0 transits with data) |
| 8.74953 d | 11180 | 1.85 | 124.9 | 4 | residue (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 1971.6; odd/even depths differ by 64.8σ; odd/even depths differ by 70.6σ (188 and 14731 ppm): an eclipsing binary at 17.4991 d?) |

![Periodogram, K2](figures/residual_k2.svg)

