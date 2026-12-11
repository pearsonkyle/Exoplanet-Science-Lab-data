# HD 235088

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293954617 | 12 | 2 min | 212,431 | 2458683 to 2460584 |

## HD 235088 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 36 | 3.9 | 0.02442 +0.00032 −0.00032 | 88.76 +0.30 −0.24 | 0.428 +0.066 −0.090 | 19.83 +0.79 −0.70 | 2.666 +0.018 −0.019 | 596 +15 −16 | ok, 36 windows |

**All missions on one line:** 36 times over 5.2 yr; T0 2459976.882681 ± 0.000427, P 7.43412604 ± 5.4e-6 d; χ²ᵣ 0.7684, scatter 3.81 min (median error 3.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -413.3 ± 553 ms/yr (ΔBIC 3.024).

![O − C of HD 235088 b](figures/HD_235088_b_oc.svg)

![HD 235088 b folded, TESS](figures/HD_235088_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 235088 b subtracted; 211,511 points over 1900.98 d, white noise 489.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.57013 d | 658.4 | 1.95 | 11.62 | 4 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 30, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.4σ (1031 and 304 ppm): an eclipsing binary at 119.1403 d?) |
| 86.80015 d | 750.3 | 4.16 | 10.89 | 2 | candidate (single event: one transit carries 92% of the SNR²) |
| 1.406848 d | 57.29 | 4.57 | 10.78 | 217 | candidate (inconsistent depths: χ²/dof 1.6; secondary eclipse at phase 0.293, 70% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 49.12532 d | 482.2 | 4.15 | 10.71 | 4 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 33, 4.8σ; another planet's transit or a gap's edge?)) |
| 67.54647 d | 470.8 | 4.15 | 10.55 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 24, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (118 and 627 ppm): an eclipsing binary at 135.0929 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

