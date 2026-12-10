# EPIC 211945201

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243244680 | 5 | 2 min, 3 min | 64,267 | 2459500 to 2461063 |
| K2 | ktwo211945201 | 2 | 29 min, 59 s | 117,827 | 2457140 to 2458175 |

## EPIC 211945201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 4.44 | 0.04346 +0.00098 −0.00082 | 87.89 +0.05 −0.06 | 0.849 +0.011 −0.011 | 23.07 +0.40 −0.39 | 3.918 +0.081 −0.079 | 1889 +86 −71 | ok, 5 windows |
| K2 | 7 | 7 | 0.638 | 0.04187 +0.00034 −0.00028 | 87.93 +0.04 −0.04 | 0.849 +0.005 −0.005 | 23.55 +0.36 −0.36 | 3.825 +0.020 −0.018 | 1753 +28 −24 | ok, 7 windows |

**All missions on one line:** 12 times over 8.5 yr; T0 2458035.971880 ± 0.000189, P 19.49215748 ± 8.6e-6 d; χ²ᵣ 0.7786, scatter 2.292 min (median error 2.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): -138.1 ± 472 ms/yr (ΔBIC 2.399).

![O − C of EPIC 211945201 b](figures/EPIC_211945201_b_oc.svg)

![EPIC 211945201 b folded, TESS](figures/EPIC_211945201_b_tess_fold.svg)

![EPIC 211945201 b folded, K2](figures/EPIC_211945201_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 211945201 b subtracted; 64,006 points over 1562.58 d, white noise 840.2 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.89483 d | 206.2 | 4.19 | 6.741 | 8 | candidate |
| 52.05941 d | 338.8 | 6.06 | 6.733 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 48.58879 d | 337.9 | 6.08 | 6.725 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 58.64029 d | 298.3 | 6.06 | 6.051 | 2 | untested (single event: one transit carries 67% of the SNR²) |
| 46.91223 d | 298.3 | 6.06 | 6.051 | 2 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 211945201 b subtracted; 117,400 points over 1035.36 d, white noise 112.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.83121 d | 329.2 | 10.9 | 19.94 | 2 | alias (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (271 and 378 ppm): an eclipsing binary at 173.6624 d?; secondary eclipse at phase 0.025, 33% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 95.51529 d | 332.3 | 10.8 | 19.91 | 2 | candidate (single event: one transit carries 65% of the SNR²; secondary eclipse at phase 0.023, 30% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 79.61157 d | 309.3 | 6.49 | 18.17 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ (62 and 327 ppm): an eclipsing binary at 159.2231 d?) |
| 83.86668 d | 310.6 | 4.01 | 14.86 | 2 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (264 and 448 ppm): an eclipsing binary at 167.7334 d?) |
| 92.25335 d | 310.4 | 4.01 | 14.85 | 2 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

