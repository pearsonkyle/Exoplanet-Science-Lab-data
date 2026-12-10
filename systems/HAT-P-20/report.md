# HAT-P-20

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26826078 | 6 | 2 min, 3 min | 78,137 | 2459500 to 2461063 |

## HAT-P-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 38 | 0.369 | 0.14332 +0.00063 −0.00074 | 86.64 +0.08 −0.08 | 0.652 +0.010 −0.010 | 11.02 +0.09 −0.09 | 1.897 +0.006 −0.006 | 20540 +180 −212 | ok, 38 windows |

**All missions on one line:** 38 times over 4.3 yr; T0 2459876.957458 ± 0.000045, P 2.87531782 ± 3.1e-7 d; χ²ᵣ 1.051, scatter 0.3974 min (median error 0.369 min). No flag.

No period stands out in the O − C.

Period change (not significant): -57.63 ± 44.8 ms/yr (ΔBIC 1.896).

![O − C of HAT-P-20 b](figures/HAT-P-20_b_oc.svg)

![HAT-P-20 b folded, TESS](figures/HAT-P-20_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-20 b subtracted; 77,826 points over 1562.68 d, white noise 1352 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.49379 d | 852.3 | 5.52 | 10.39 | 5 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 14.8) |
| 29.59838 d | 1041 | 6.2 | 10.27 | 3 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 38.0; odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (1545 and 582 ppm): an eclipsing binary at 59.1968 d?) |
| 23.59536 d | 842.2 | 6.1 | 9.992 | 4 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (1455 and 550 ppm): an eclipsing binary at 47.1907 d?) |
| 28.79118 d | 1042 | 5.65 | 9.371 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (1515 and 570 ppm): an eclipsing binary at 57.5824 d?) |
| 9.414519 d | 669.6 | 2.41 | 8.764 | 12 | candidate (inconsistent depths: χ²/dof 8.4) |

![Periodogram, TESS](figures/residual_tess.svg)

