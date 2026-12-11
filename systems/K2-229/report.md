# K2-229

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98720809 | 2 | 2 min | 25,698 | 2459554 to 2460799 |
| K2 | ktwo228801451 | 1 | 29 min | 2,474 | 2457583 to 2457652 |

## K2-229 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | folded (SNR 7.17) | — | 0.01423 +0.00057 −0.00092 | 87.04 +2.06 −3.07 | 0.183 +0.192 −0.127 | 3.55 +0.04 −0.05 | 1.268 +0.026 −0.061 | 202 +16 −25 | ok, 60 windows |
| K2 | 94 | folded (SNR 14.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 83 transits folded at one period: T0 2460176.40269 ± 0.00193, P 0.5842570 ± 0.00000313 d, 255 ppm in the fold.

K2: too shallow to time transit by transit; all 118 transits folded at one period: T0 2457617.35531 ± 0.000878, P 0.5842648 ± 0.0000257 d, 228 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-229 b folded, TESS](figures/K2-229_b_tess_fold.svg)

## K2-229 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 5 | 4.88 | 0.02478 +0.00061 −0.00062 | 88.09 +0.10 −0.10 | 0.697 +0.029 −0.033 | 20.92 +0.27 −0.30 | 2.286 +0.081 −0.074 | 614 +31 −30 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.1 yr; T0 2457619.650328 ± 0.001430, P 8.32995018 ± 7.3e-4 d; χ²ᵣ 1.376, scatter 6.97 min (median error 4.88 min). No flag.

![O − C of K2-229 c](figures/K2-229_c_oc.svg)

![K2-229 c folded, K2](figures/K2-229_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-229 b, K2-229 c subtracted; 25,577 points over 1244.84 d, white noise 1169 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.01659 d | 800.3 | 3.35 | 7.343 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.34499 d | 589.4 | 4.78 | 7.168 | 4 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (155 and 786 ppm): an eclipsing binary at 22.6900 d?) |
| 5.672423 d | 517.1 | 3.79 | 6.889 | 7 | alias |
| 9.187559 d | 485 | 5.18 | 6.624 | 5 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (888 and 340 ppm): an eclipsing binary at 18.3751 d?) |
| 7.526432 d | 856.3 | 1.16 | 6.539 | 5 | unstable (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 162, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-229 b, K2-229 c subtracted; 2,433 points over 69.0389 d, white noise 62.86 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.31861 d | 741.3 | 1.21 | 6.724 | 1 |  (1 transit with data) |
| 0.6025803 d | 74 | 5.17 | 6.067 | 92 | unstable |
| 13.63905 d | 397.3 | 3.27 | 5.451 | 4 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, 3.3σ; another planet's transit or a gap's edge?)) |
| 0.5671948 d | 71.73 | 4.3 | 5.314 | 97 | unstable |
| 1.204857 d | 75.7 | 5.65 | 4.655 | 46 | alias |

![Periodogram, K2](figures/residual_k2.svg)

