# K2-110

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287333762 | 1 | 2 min | 11,497 | 2460775 to 2460799 |
| K2 | ktwo212521166 | 2 | 29 min, 59 s | 99,000 | 2457217 to 2458247 |

## K2-110 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 9.56 | 0.03706 +0.00287 −0.00307 | 89.63 +0.26 −0.40 | 0.173 +0.186 −0.123 | 30.38 +0.92 −0.85 | 3.100 +0.119 −0.169 | 1373 +221 −218 | ok, 1 window |
| K2 | 11 | 11 | 4.43 | 0.03401 +0.00044 −0.00055 | 89.78 +0.14 −0.22 | 0.100 +0.095 −0.066 | 29.73 +0.42 −0.50 | 3.206 +0.045 −0.038 | 1156 +30 −37 | ok, 11 windows |

**All missions on one line:** 12 times over 9.8 yr; T0 2457718.964109 ± 0.002400, P 13.86355239 ± 5.4e-5 d; χ²ᵣ 8.067, scatter 27.05 min (median error 4.59 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 661.9 ± 2370 ms/yr (ΔBIC 1.855).

![O − C of K2-110 b](figures/K2-110_b_oc.svg)

![K2-110 b folded, TESS](figures/K2-110_b_tess_fold.svg)

![K2-110 b folded, K2](figures/K2-110_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-110 b subtracted; 11,421 points over 23.7097 d, white noise 1888 ppm; periods 0.5 to 10.731 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.994721 d | 397 | 1.69 | 5.191 | 17 | candidate |
| 0.7055996 d | 330.1 | 1.65 | 5.145 | 23 | candidate |
| 9.874692 d | 1180 | 1.42 | 5.034 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 0.6855592 d | 548.7 | 0.548 | 4.88 | 23 | candidate |
| 4.975319 d | 1390 | 0.611 | 4.713 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-110 b subtracted; 98,438 points over 1029.08 d, white noise 221.2 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 8.28. Listed: 52.22064 d (1974 ppm, SNR 32.52, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.22064 d | 1974 | 2.39 | 32.52 | 2 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 19, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even transits offset by 9.7 min (3.3σ): an eccentric eclipsing binary at 104.4413 d?) |
| 39.28861 d | 1538 | 2.48 | 32.48 | 3 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 234.0; odd/even depths differ by 16.5σ; odd/even depths differ by 16.3σ (975 and 2585 ppm): an eclipsing binary at 78.5772 d?) |
| 65.04882 d | 1515 | 2.82 | 28.66 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 15, -12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.0σ; odd/even depths differ by 17.7σ (605 and 2474 ppm): an eclipsing binary at 130.0976 d?; odd/even transits offset by -15.2 min (4.2σ): an eccentric eclipsing binary at 130.0976 d?) |
| 63.05439 d | 1285 | 2.6 | 26.28 | 3 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 242.8; odd/even depths differ by 21.2σ; odd/even depths differ by 21.1σ (2552 and 460 ppm): an eclipsing binary at 126.1088 d?) |
| 26.11028 d | 904.6 | 2.46 | 22.29 | 4 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 258.7; odd/even depths differ by 27.4σ; odd/even depths differ by 23.9σ (26 and 1994 ppm): an eclipsing binary at 52.2206 d?) |

![Periodogram, K2](figures/residual_k2.svg)

