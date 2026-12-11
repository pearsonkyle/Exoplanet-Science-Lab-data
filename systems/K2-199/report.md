# K2-199

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 2621212 | 1 | 2 min | 11,183 | 2460775 to 2460799 |
| K2 | ktwo212779596 | 2 | 29 min, 59 s | 98,328 | 2457218 to 2458247 |

## K2-199 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 5.71) | — | — | — | — | — | — | — | not run |
| K2 | 44 | 32 | 3.57 | 0.02496 +0.00037 −0.00042 | 88.41 +0.42 −0.34 | 0.334 +0.062 −0.083 | 12.07 +0.28 −0.28 | 1.973 +0.021 −0.018 | 623 +18 −21 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 32 times over 2.8 yr; T0 2457989.608107 ± 0.000348, P 3.22540175 ± 2.8e-6 d; χ²ᵣ 1.01, scatter 6.822 min (median error 3.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1765 ± 3760 ms/yr (ΔBIC 3.244).

![O − C of K2-199 b](figures/K2-199_b_oc.svg)

![K2-199 b folded, K2](figures/K2-199_b_k2_fold.svg)

## K2-199 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.52) | — | — | — | — | — | — | — | not run |
| K2 | 19 | 15 | 2.38 | 0.03885 +0.00046 −0.00053 | 88.67 +0.15 −0.14 | 0.484 +0.039 −0.045 | 20.86 +0.47 −0.49 | 2.471 +0.022 −0.021 | 1509 +36 −41 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 2.8 yr; T0 2457982.502941 ± 0.000467, P 7.37448722 ± 8.3e-6 d; χ²ᵣ 2.789, scatter 10.67 min (median error 2.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2398 ± 14000 ms/yr (ΔBIC 2.626).

![O − C of K2-199 c](figures/K2-199_c_oc.svg)

![K2-199 c folded, K2](figures/K2-199_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-199 b, K2-199 c subtracted; 11,107 points over 23.6971 d, white noise 1907 ppm; periods 0.5 to 10.515 d; the periodogram's noise floor is SNR 4.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.773661 d | 3242 | 3.23 | 13.56 | 1 |  (1 transit with data) |
| 9.071988 d | 3294 | 3.14 | 13.54 | 1 |  (1 transit with data) |
| 9.565964 d | 1952 | 3.21 | 11.49 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -5.4σ; another planet's transit or a gap's edge?)) |
| 5.313681 d | 1352 | 2.97 | 9.285 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 3, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.7σ (3367 and 357 ppm): an eclipsing binary at 10.6274 d?) |
| 3.632091 d | 1348 | 2.62 | 8.584 | 4 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (1999 and 88 ppm): an eclipsing binary at 7.2642 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-199 b, K2-199 c subtracted; 97,572 points over 1028.64 d, white noise 104.6 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 9.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.15858 d | 1595 | 1.26 | 26.53 | 3 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 25, -6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 9.5σ (971 and 2124 ppm): an eclipsing binary at 78.3172 d?) |
| 31.09623 d | 2752 | 0.639 | 22.76 | 2 | candidate (odd/even depths differ by 13.2σ (574 and 3091 ppm): an eclipsing binary at 62.1925 d?) |
| 20.72008 d | 1201 | 0.81 | 21.08 | 3 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 142.7; odd/even depths differ by 16.3σ; odd/even depths differ by 20.1σ (2264 and 74 ppm): an eclipsing binary at 41.4402 d?) |
| 23.27702 d | 885.5 | 1.51 | 15.61 | 3 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 69.5; odd/even depths differ by 6.9σ (837 and 1883 ppm): an eclipsing binary at 46.5540 d?; odd/even transits offset by -50.4 min (11.3σ): an eccentric eclipsing binary at 46.5540 d?) |
| 10.7752 d | 712.1 | 0.651 | 15.46 | 6 | alias (one transit deviates (epoch 92, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 14.1σ (96 and 1392 ppm): an eclipsing binary at 21.5504 d?) |

![Periodogram, K2](figures/residual_k2.svg)

