# HD 189733

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 256364928 | 3 | 2 min | 50,529 | 2459420 to 2460533 |

## HD 189733 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 34 | 0.103 | 0.15621 +0.00037 −0.00030 | 85.75 +0.03 −0.03 | 0.661 +0.003 −0.003 | 8.91 +0.02 −0.02 | 1.812 +0.002 −0.003 | 24401 +116 −93 | ok, 34 windows |

**All missions on one line:** 34 times over 3.0 yr; T0 2459801.470496 ± 0.000013, P 2.21857486 ± 7.0e-8 d; χ²ᵣ 1.126, scatter 0.1605 min (median error 0.103 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2.838 ± 14.8 ms/yr (ΔBIC 3.485).

![O − C of HD 189733 b](figures/HD_189733_b_oc.svg)

![HD 189733 b folded, TESS](figures/HD_189733_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 189733 b subtracted; 50,284 points over 1113.14 d, white noise 343.5 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.66159 d | 757.4 | 3.96 | 17.21 | 4 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 56.6) |
| 27.47756 d | 1394 | 4.69 | 16.55 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 6.3σ (1638 and 691 ppm): an eclipsing binary at 54.9551 d?; odd/even transits offset by 115.7 min (3.2σ): an eccentric eclipsing binary at 54.9551 d?) |
| 26.49538 d | 1375 | 5.1 | 16.05 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 13, -3.1σ; another planet's transit or a gap's edge?)) |
| 41.21406 d | 1430 | 5.1 | 16.04 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 46.3659 d | 1420 | 5.1 | 16.04 | 2 | alias (single event: one transit carries 92% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

