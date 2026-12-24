# K2-58

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437703489 | 2 | 2 min | 25,666 | 2459448 to 2460828 |
| K2 | ktwo206026904 | 1 | 29 min | 3,075 | 2456977 to 2457046 |

## K2-58 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 7.38) | — | 0.04200 +0.01157 −0.00702 | 87.17 +0.74 −0.56 | 0.872 +0.080 −0.168 | 17.48 +2.33 −1.92 | 1.777 +0.474 −0.344 | 1764 +1106 −541 | ok, 5 windows |
| K2 | 10 | 9 | 2.74 | 0.03206 +0.00102 −0.00099 | 87.38 +0.48 −0.46 | 0.812 +0.044 −0.064 | 17.81 +2.29 −1.84 | 1.931 +0.060 −0.054 | 1028 +66 −63 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 8 transits folded at one period: T0 2460139.39634 ± 0.00269, P 7.0523613 ± 0.0000476 d, 1340 ppm in the fold.

**All missions on one line:** 9 times over 0.2 yr; T0 2457001.082042 ± 0.000652, P 7.05203969 ± 2.6e-4 d; χ²ᵣ 0.8059, scatter 3.802 min (median error 2.74 min). No flag.

![O − C of K2-58 b](figures/K2-58_b_oc.svg)

![K2-58 b folded, TESS](figures/K2-58_b_tess_fold.svg)

![K2-58 b folded, K2](figures/K2-58_b_k2_fold.svg)

## K2-58 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| K2 | 26 | 23 | 7.49 | 0.01862 +0.00070 −0.00063 | 87.38 +1.62 −1.61 | 0.413 +0.190 −0.243 | 9.10 +0.75 −0.99 | 1.978 +0.066 −0.071 | 347 +27 −23 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 23 times over 0.2 yr; T0 2457004.956409 ± 0.001720, P 2.53716641 ± 2.2e-4 d; χ²ᵣ 3.179, scatter 21.43 min (median error 7.49 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-58 c](figures/K2-58_c_oc.svg)

![K2-58 c folded, K2](figures/K2-58_c_k2_fold.svg)

## K2-58 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.25) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 12 | 0.02150 +0.00109 −0.00132 | 88.92 +0.29 −0.26 | 0.736 +0.076 −0.124 | 39.16 +5.78 −4.61 | 3.172 +0.165 −0.177 | 462 +48 −55 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457020.951860 ± 0.002510, P 22.87043038 ± 5.9e-3 d; χ²ᵣ 0.3054, scatter 3.542 min (median error 12 min). No flag.

![O − C of K2-58 d](figures/K2-58_d_oc.svg)

![K2-58 d folded, K2](figures/K2-58_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-58 b, K2-58 c, K2-58 d subtracted; 25,548 points over 1380.53 d, white noise 2491 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.81. Listed: 13.81375 d (2541 ppm, SNR 12.86, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.81375 d | 2541 | 12.7 | 12.86 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 12.46654 d | 2540 | 5.02 | 10.54 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 18.68411 d | 1846 | 2.53 | 8.379 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 73, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.0σ (3120 and 876 ppm): an eclipsing binary at 37.3682 d?) |
| 18.43192 d | 1224 | 5.05 | 8.334 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 74, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.8σ (92 and 1546 ppm): an eclipsing binary at 36.8638 d?) |
| 5.930179 d | 847.6 | 3.77 | 7.517 | 6 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 232, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (349 and 1371 ppm): an eclipsing binary at 11.8604 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-58 b, K2-58 c, K2-58 d subtracted; 3,010 points over 69.0796 d, white noise 81.7 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.06. Listed: 29.81519 d (666 ppm, SNR 11.12, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.81519 d | 666 | 2.35 | 11.12 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 12.39878 d | 616 | 0.854 | 10.37 | 0 |  (0 transits with data) |
| 22.0815 d | 393.3 | 4.36 | 10.13 | 3 | unstable (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (612 and 342 ppm): an eclipsing binary at 44.1630 d?; odd/even transits offset by 79.8 min (4.4σ): an eccentric eclipsing binary at 44.1630 d?) |
| 19.05456 d | 568.1 | 3.58 | 9.827 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, -3.2σ; another planet's transit or a gap's edge?)) |
| 12.70034 d | 296.8 | 3.76 | 9.579 | 6 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.6; odd/even depths differ by 3.6σ; odd/even depths differ by 3.4σ (397 and 182 ppm): an eclipsing binary at 25.4007 d?) |

![Periodogram, K2](figures/residual_k2.svg)
