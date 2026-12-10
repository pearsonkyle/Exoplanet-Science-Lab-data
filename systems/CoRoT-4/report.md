# CoRoT-4

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 36440357 | 3 | 2 min | 46,316 | 2458468 to 2460689 |

## CoRoT-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 3.98 | 0.10923 +0.00218 −0.00241 | 89.07 +0.42 −0.31 | 0.270 +0.086 −0.121 | 16.70 +0.30 −0.31 | 4.529 +0.063 −0.070 | 11932 +481 −522 | ok, 7 windows |

**All missions on one line:** 7 times over 6.0 yr; T0 2459303.476769 ± 0.001210, P 9.20162465 ± 1.4e-5 d; χ²ᵣ 1.193, scatter 5.498 min (median error 3.98 min). No flag.

![O − C of CoRoT-4 b](figures/CoRoT-4_b_oc.svg)

![CoRoT-4 b folded, TESS](figures/CoRoT-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-4 b subtracted; 46,143 points over 2220.62 d, white noise 8346 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.04914 d | 10050 | 1.4 | 9.464 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?)) |
| 8.14097 d | 4345 | 1.48 | 8.459 | 8 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 269, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (5927 and 2836 ppm): an eclipsing binary at 16.2819 d?) |
| 6.925188 d | 3541 | 1.8 | 8.398 | 10 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 16.6; odd/even depths differ by 7.7σ; odd/even depths differ by 7.5σ (7412 and 976 ppm): an eclipsing binary at 13.8504 d?) |
| 2.77369 d | 2098 | 2.06 | 8.049 | 24 | candidate (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 8.3) |
| 9.154578 d | 4274 | 1.61 | 8.041 | 7 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 240, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (1047 and 5749 ppm): an eclipsing binary at 18.3092 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

