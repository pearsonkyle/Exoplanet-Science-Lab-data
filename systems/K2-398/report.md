# K2-398

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281660552 | 3 | 2 min | 45,994 | 2459527 to 2460286 |
| K2 | ktwo248463350 | 1 | 29 min | 3,293 | 2457906 to 2457985 |

## K2-398 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| K2 | 12 | not recovered (fold SNR 6.19) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.19; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-398 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.06) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 17.7 | 0.03677 +0.00143 −0.00148 | 88.34 +0.17 −0.16 | 0.687 +0.044 −0.052 | 23.60 +0.92 −0.89 | 4.737 +0.187 −0.196 | 1352 +107 −106 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.06; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2457949.265879 ± 0.004960, P 18.79030623 ± 5.0e-3 d; χ²ᵣ 1.401, scatter 13.02 min (median error 17.7 min). No flag.

![O − C of K2-398 c](figures/K2-398_c_oc.svg)

![K2-398 c folded, K2](figures/K2-398_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-398 b, K2-398 c subtracted; 45,835 points over 758.762 d, white noise 4974 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6384701 d | 622.1 | 0.795 | 5.478 | 102 | candidate |
| 9.410018 d | 1969 | 1.12 | 5.344 | 7 | alias |
| 1.604341 d | 1094 | 0.558 | 5.082 | 40 | alias |
| 5.311542 d | 1232 | 1.58 | 5.022 | 12 | candidate |
| 1.287255 d | 892.3 | 0.68 | 5.013 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-398 b, K2-398 c subtracted; 3,114 points over 78.8671 d, white noise 237.9 ppm; periods 0.5 to 39.434 d; the periodogram's noise floor is SNR 5.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.49158 d | 3746 | 7.8 | 24.08 | 2 | alias (single event: one transit carries 62% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (3214 and 4237 ppm): an eclipsing binary at 74.9832 d?) |
| 31.48529 d | 4601 | 4.64 | 18.48 | 1 |  (1 transit with data; odd/even depths differ by 8.1σ (1300 and 4565 ppm): an eclipsing binary at 62.9706 d?) |
| 18.78014 d | 2468 | 4.53 | 18.22 | 4 | residue (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 71.3; odd/even depths differ by 14.1σ; odd/even depths differ by 14.0σ (106 and 3975 ppm): an eclipsing binary at 37.5603 d?) |
| 25.34443 d | 5026 | 3.37 | 17.83 | 1 | alias (1 transit with data; odd/even depths differ by 10.7σ (338 and 4998 ppm): an eclipsing binary at 50.6889 d?) |
| 24.85798 d | 3614 | 1.97 | 17.19 | 3 | threshold (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 1, -8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 11.5σ (239 and 4698 ppm): an eclipsing binary at 49.7160 d?) |

![Periodogram, K2](figures/residual_k2.svg)

