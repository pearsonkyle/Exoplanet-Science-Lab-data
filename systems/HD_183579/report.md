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

**TESS:** HD 183579 b subtracted; 80,992 points over 2550.57 d, white noise 397.7 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.81. Listed: 35.94012 d (375.1 ppm, SNR 10.72, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.94012 d | 375.1 | 6.71 | 10.72 | 3 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.9σ (420 and 879 ppm): an eclipsing binary at 71.8802 d?; odd/even transits offset by -135.5 min (8.5σ): an eccentric eclipsing binary at 71.8802 d?) |
| 51.79413 d | 359.8 | 7.94 | 10.32 | 2 | candidate (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.4σ (222 and 427 ppm): an eclipsing binary at 103.5883 d?) |
| 58.60914 d | 359.7 | 7.94 | 10.32 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 47.38612 d | 359.6 | 7.94 | 10.31 | 2 | candidate (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.4σ (222 and 426 ppm): an eclipsing binary at 94.7722 d?) |
| 54.31759 d | 348.8 | 4.79 | 10.02 | 2 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
