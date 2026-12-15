# Kepler-1530

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298892283 | 12 | 30 min, 2 min | 166,912 | 2458683 to 2460559 |
| Kepler | kplr010788461 | 1 | 29 min | 4,441 | 2455740 to 2455833 |

## Kepler-1530 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 109 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 13.4) | — | 0.01454 +0.00127 −0.00130 | 88.73 +0.89 −1.29 | 0.214 +0.213 −0.149 | 9.68 +0.33 −0.37 | 2.012 +0.086 −0.128 | 212 +39 −36 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455786.45388 ± 0.00178, P 2.5904139 ± 0.000171 d, 310 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1530 b folded, Kepler](figures/Kepler-1530_b_kepler_fold.svg)

## Kepler-1530 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 4.14) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 8.31) | — | 0.01517 +0.00112 −0.00108 | 88.89 +0.76 −0.74 | 0.306 +0.197 −0.208 | 15.76 +0.60 −0.57 | 2.473 +0.148 −0.205 | 230 +35 −32 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455785.92319 ± 0.0029, P 5.3236652 ± 0.000573 d, 257 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1530 c folded, Kepler](figures/Kepler-1530_c_kepler_fold.svg)

## Kepler-1530 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 6.31) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 8 | 6.18 | 0.03075 +0.00099 −0.00100 | 89.10 +0.43 −0.31 | 0.361 +0.108 −0.167 | 23.01 +0.80 −0.91 | 2.951 +0.093 −0.089 | 945 +62 −61 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 0.2 yr; T0 2455788.274691 ± 0.001760, P 9.20782627 ± 7.4e-4 d; χ²ᵣ 1.221, scatter 11.68 min (median error 6.18 min). No flag.

![O − C of Kepler-1530 d](figures/Kepler-1530_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1530 d folded, Kepler](figures/Kepler-1530_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1530 b, Kepler-1530 c, Kepler-1530 d subtracted; 166,124 points over 1875.84 d, white noise 9620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.00975 d | 15070 | 0.711 | 7.548 | 1 |  (1 transit with data) |
| 91.68045 d | 5571 | 6.92 | 7.037 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 94.79679 d | 4969 | 3.56 | 6.668 | 3 | candidate |
| 90.35827 d | 3819 | 5.4 | 6.522 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 93.10747 d | 7681 | 1.66 | 6.419 | 2 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (5400 and 15632 ppm): an eclipsing binary at 186.2149 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1530 b, Kepler-1530 c, Kepler-1530 d subtracted; 4,431 points over 93.3612 d, white noise 176.9 ppm; periods 0.5 to 46.681 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.60967 d | 579.9 | 8.36 | 14.15 | 3 | residue (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 2, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.7σ (323 and 731 ppm): an eclipsing binary at 67.2193 d?) |
| 22.39934 d | 589.4 | 7.23 | 13.5 | 3 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 3, 6.7σ; another planet's transit or a gap's edge?)) |
| 18.11504 d | 433.6 | 8.05 | 13.28 | 5 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (567 and 349 ppm): an eclipsing binary at 36.2301 d?) |
| 32.27974 d | 493.3 | 9.39 | 12.76 | 3 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 57.8; odd/even depths differ by 10.0σ; odd/even depths differ by 9.6σ (-5 and 774 ppm): an eclipsing binary at 64.5595 d?) |
| 29.88821 d | 577.3 | 6.6 | 12.76 | 3 | residue (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 48.8; odd/even depths differ by 8.4σ; odd/even depths differ by 8.3σ (61 and 853 ppm): an eclipsing binary at 59.7764 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

