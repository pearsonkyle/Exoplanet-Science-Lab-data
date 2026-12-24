# K2-19

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281885301 | 3 | 2 min | 47,234 | 2459527 to 2460285 |
| K2 | ktwo201505350 | 1 | 29 min | 3,491 | 2456810 to 2456890 |

## K2-19 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 3.65 | 0.07485 +0.00180 −0.00201 | 88.74 +0.27 −0.24 | 0.480 +0.068 −0.093 | 19.77 +0.77 −0.77 | 3.256 +0.062 −0.059 | 5603 +272 −296 | ok, 8 windows |
| K2 | 10 | 10 | 0.974 | 0.07601 +0.00078 −0.00090 | 88.76 +0.23 −0.20 | 0.470 +0.057 −0.072 | 19.81 +0.67 −0.72 | 3.275 +0.026 −0.024 | 5777 +119 −137 | ok, 10 windows |

**All missions on one line:** 18 times over 9.5 yr; T0 2456955.954042 ± 0.001550, P 7.92095122 ± 2.2e-5 d; χ²ᵣ 67.22, scatter 22.23 min (median error 1.94 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1495.8 d, half-amplitude 119.8 ± 23.6 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00000881.

![O − C of K2-19 b](figures/K2-19_b_oc.svg)

![K2-19 b folded, TESS](figures/K2-19_b_tess_fold.svg)

![K2-19 b folded, K2](figures/K2-19_b_k2_fold.svg)

## K2-19 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 4 | 3.76 | 0.04480 +0.00106 −0.00119 | 89.29 +0.31 −0.24 | 0.357 +0.103 −0.148 | 25.95 +1.05 −0.98 | 3.796 +0.083 −0.075 | 2007 +96 −105 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2456841.089589 ± 0.002630, P 11.90843571 ± 1.4e-3 d; χ²ᵣ 4.258, scatter 6.721 min (median error 3.76 min). No flag.

![O − C of K2-19 c](figures/K2-19_c_oc.svg)

![K2-19 c folded, K2](figures/K2-19_c_k2_fold.svg)

## K2-19 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| K2 | 31 | folded (SNR 12.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 32 transits folded at one period: T0 2456851.56827 ± 0.00176, P 2.5084156 ± 0.000191 d, 234 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-19 b, K2-19 c, K2-19 d subtracted; 47,063 points over 758.936 d, white noise 4676 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.81623 d | 2654 | 6.21 | 7.968 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 44.42975 d | 2649 | 6.21 | 7.932 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 39.49311 d | 2649 | 6.21 | 7.932 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 1.11574 d | 894.5 | 0.686 | 5.827 | 59 | candidate |
| 4.080292 d | 1017 | 1.37 | 5.212 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-19 b, K2-19 c, K2-19 d subtracted; 3,435 points over 79.8884 d, white noise 129.8 ppm; periods 0.5 to 39.944 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.63299 d | 396.9 | 7.83 | 11.95 | 3 | residue (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 1, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 6.2σ (187 and 605 ppm): an eclipsing binary at 55.2660 d?) |
| 13.81567 d | 296.7 | 6.34 | 10.83 | 6 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 17.7; odd/even depths differ by 4.4σ; odd/even depths differ by 4.9σ (179 and 452 ppm): an eclipsing binary at 27.6313 d?; odd/even transits offset by -133.1 min (3.1σ): an eccentric eclipsing binary at 27.6313 d?) |
| 19.19632 d | 639.7 | 2.29 | 10.58 | 3 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (291 and 841 ppm): an eclipsing binary at 38.3926 d?) |
| 12.56108 d | 437.7 | 3.07 | 10.11 | 6 | residue |
| 23.80913 d | 507.6 | 4.71 | 10.09 | 3 | residue (odd/even depths differ by 3.1σ (779 and 434 ppm): an eclipsing binary at 47.6183 d?) |

![Periodogram, K2](figures/residual_k2.svg)
