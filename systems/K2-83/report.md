# K2-83

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 242988068 | 5 | 2 min | 76,000 | 2459448 to 2460259 |
| K2 | ktwo210508766 | 1 | 29 min | 3,125 | 2457062 to 2457133 |

## K2-83 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| K2 | 25 | 21 | 6.46 | 0.02919 +0.00069 −0.00071 | 89.67 +0.23 −0.36 | 0.080 +0.088 −0.056 | 13.87 +0.43 −0.38 | 1.554 +0.042 −0.046 | 852 +41 −41 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 0.2 yr; T0 2457097.281549 ± 0.001050, P 2.74695801 ± 1.5e-4 d; χ²ᵣ 1.202, scatter 8.194 min (median error 6.46 min). No flag.

No period stands out in the O − C.

![O − C of K2-83 b](figures/K2-83_b_oc.svg)

![K2-83 b folded, K2](figures/K2-83_b_k2_fold.svg)

## K2-83 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 6.23) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 5.82 | 0.03415 +0.00077 −0.00081 | 89.85 +0.10 −0.16 | 0.085 +0.095 −0.059 | 33.21 +1.00 −0.76 | 2.402 +0.061 −0.065 | 1166 +53 −54 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.23; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457096.263174 ± 0.002010, P 9.99636111 ± 1.1e-3 d; χ²ᵣ 2.09, scatter 6.272 min (median error 5.82 min). No flag.

![O − C of K2-83 c](figures/K2-83_c_oc.svg)

![K2-83 c folded, K2](figures/K2-83_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-83 b, K2-83 c subtracted; 75,727 points over 811.682 d, white noise 5887 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.63634 d | 1954 | 2.93 | 7.94 | 9 | alias (inconsistent depths: χ²/dof 6.8; odd/even depths differ by 4.5σ; odd/even depths differ by 4.1σ (1017 and 3039 ppm): an eclipsing binary at 25.2727 d?) |
| 15.6329 d | 3260 | 1.45 | 7.649 | 7 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 3, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.8σ (5314 and 1191 ppm): an eclipsing binary at 31.2658 d?) |
| 69.22447 d | 7826 | 0.976 | 7.448 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 26.91884 d | 2576 | 2.53 | 7.328 | 5 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 2, 4.8σ; another planet's transit or a gap's edge?)) |
| 24.29977 d | 3326 | 1.31 | 6.753 | 5 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 2, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-83 b, K2-83 c subtracted; 3,056 points over 70.7143 d, white noise 209.5 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 5.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6333133 d | 10940 | 0.18 | 14.49 | 0 | threshold (0 transits with data) |
| 0.6130635 d | 9649 | 0.149 | 14.38 | 0 | alias (0 transits with data) |
| 0.6947806 d | 25400 | 0.218 | 14.2 | 0 | threshold (0 transits with data) |
| 0.9400089 d | 18330 | 0.186 | 13.66 | 0 | threshold (0 transits with data) |
| 0.9808583 d | 25750 | 0.207 | 13.6 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

