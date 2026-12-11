# HD 183579

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 320004517 | 5 | 2 min | 81,361 | 2458654 to 2461205 |

## HD 183579 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 1.44 | 0.03297 +0.00029 −0.00028 | 89.10 +0.06 −0.07 | 0.494 +0.028 −0.027 | 29.57 +0.49 −0.54 | 4.354 +0.025 −0.023 | 1087 +19 −18 | ok, 7 windows |

**All missions on one line:** 7 times over 6.9 yr; T0 2459744.284505 ± 0.000380, P 17.47132594 ± 6.5e-6 d; χ²ᵣ 0.1714, scatter 0.4972 min (median error 1.44 min). No flag.

![O − C of HD 183579 b](figures/HD_183579_b_oc.svg)

![HD 183579 b folded, TESS](figures/HD_183579_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 183579 b subtracted; 80,980 points over 2550.57 d, white noise 397.8 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.86. Listed: 35.94012 d (375.1 ppm, SNR 10.47, 3 transits); 28.18993 d (264.3 ppm, SNR 10.09, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.94012 d | 375.1 | 6.71 | 10.47 | 3 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.8σ (419 and 878 ppm): an eclipsing binary at 71.8802 d?; odd/even transits offset by -135.5 min (8.3σ): an eccentric eclipsing binary at 71.8802 d?) |
| 54.31759 d | 348.8 | 4.79 | 10.13 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 69.59441 d | 348.8 | 4.79 | 10.13 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 46.39627 d | 348.8 | 4.79 | 10.13 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 28.18993 d | 264.3 | 3.73 | 10.09 | 4 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 79, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

