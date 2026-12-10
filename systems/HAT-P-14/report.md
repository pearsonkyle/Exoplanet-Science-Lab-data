# HAT-P-14

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 101721385 | 5 | 2 min | 86,010 | 2458984 to 2460506 |

## HAT-P-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 26 | 1.01 | 0.08182 +0.00130 −0.00137 | 83.06 +0.17 −0.17 | 0.903 +0.006 −0.007 | 8.36 +0.15 −0.15 | 2.280 +0.019 −0.018 | 6694 +214 −222 | ok, 26 windows |

**All missions on one line:** 26 times over 4.2 yr; T0 2459590.876738 ± 0.000137, P 4.62766147 ± 1.2e-6 d; χ²ᵣ 0.8171, scatter 0.8658 min (median error 1.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): 32.7 ± 152 ms/yr (ΔBIC 3.212).

![O − C of HAT-P-14 b](figures/HAT-P-14_b_oc.svg)

![HAT-P-14 b folded, TESS](figures/HAT-P-14_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-14 b subtracted; 85,688 points over 1522.66 d, white noise 805.1 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.41006 d | 533.3 | 4.08 | 7.614 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 72.36905 d | 533.3 | 4.08 | 7.614 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 65.79005 d | 533.3 | 4.08 | 7.614 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 55.6687 d | 411.4 | 4.08 | 7.23 | 3 | alias (single event: one transit carries 70% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (285 and 658 ppm): an eclipsing binary at 111.3374 d?) |
| 48.25286 d | 376 | 6.77 | 7.214 | 3 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

