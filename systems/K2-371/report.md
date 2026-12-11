# K2-371

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366622912 | 6 | 2 min | 95,180 | 2458492 to 2460286 |
| K2 | ktwo211399359 | 2 | 29 min, 59 s | 75,035 | 2457140 to 2458302 |

## K2-371 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | 44 | 2.8 | 0.14972 +0.00242 −0.00256 | 88.41 +0.89 −0.72 | 0.309 +0.119 −0.169 | 11.11 +0.43 −0.50 | 2.375 +0.036 −0.032 | 22416 +731 −759 | ok, 44 windows |
| K2 | 40 | 38 | 1.08 | 0.15212 +0.00178 −0.00133 | 89.13 +0.57 −0.57 | 0.175 +0.107 −0.114 | 11.44 +0.14 −0.24 | 2.372 +0.016 −0.013 | 23141 +545 −402 | ok, 38 windows |

**All missions on one line:** 82 times over 8.6 yr; T0 2458019.818696 ± 0.000110, P 3.11489701 ± 4.8e-7 d; χ²ᵣ 1.335, scatter 6.793 min (median error 2.49 min). No flag.

No period stands out in the O − C.

Period change (not significant): 22.67 ± 28.6 ms/yr (ΔBIC 3.567).

![O − C of K2-371 b](figures/K2-371_b_oc.svg)

![K2-371 b folded, TESS](figures/K2-371_b_tess_fold.svg)

![K2-371 b folded, K2](figures/K2-371_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-371 b subtracted; 94,890 points over 1793.91 d, white noise 11920 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 7.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.67189 d | 13310 | 1.61 | 10 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 57.0313 d | 10910 | 1.61 | 9.305 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 40.74381 d | 8612 | 1.61 | 9.217 | 4 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 26, -3.5σ; another planet's transit or a gap's edge?)) |
| 85.54678 d | 11990 | 1.75 | 8.879 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 78.96626 d | 11980 | 1.75 | 8.875 | 2 | alias (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-371 b subtracted; 74,639 points over 1162.53 d, white noise 1202 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 15.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.45449 d | 15030 | 2.86 | 51.08 | 2 | residue (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 27, -9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 16.8σ (8877 and 18016 ppm): an eclipsing binary at 82.9090 d?; odd/even transits offset by -70.8 min (24.7σ): an eccentric eclipsing binary at 82.9090 d?) |
| 78.76164 d | 15010 | 3.66 | 50.94 | 2 | residue (single event: one transit carries 68% of the SNR²) |
| 68.91643 d | 15010 | 3.66 | 50.94 | 2 | residue (single event: one transit carries 68% of the SNR²) |
| 61.25905 d | 15010 | 3.66 | 50.94 | 2 | residue (single event: one transit carries 68% of the SNR²) |
| 55.13315 d | 15010 | 3.66 | 50.94 | 2 | residue (single event: one transit carries 68% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

