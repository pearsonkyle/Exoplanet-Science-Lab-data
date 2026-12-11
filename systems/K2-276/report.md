# K2-276

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14570090 | 5 | 2 min | 76,972 | 2459500 to 2460286 |
| K2 | ktwo212130773 | 2 | 29 min | 5,330 | 2457140 to 2458302 |

## K2-276 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 6 | 19.7 | 0.04633 +0.00122 −0.00128 | 89.90 +0.07 −0.11 | 0.054 +0.060 −0.037 | 30.15 +0.77 −0.59 | 4.950 +0.098 −0.128 | 2146 +115 −117 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 3.1 yr; T0 2457825.614970 ± 0.025000, P 18.71454301 ± 8.8e-4 d; χ²ᵣ 39.1, scatter 84 min (median error 19.7 min). Flags: excess scatter.

![O − C of K2-276 b](figures/K2-276_b_oc.svg)

![K2-276 b folded, K2](figures/K2-276_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-276 b subtracted; 76,696 points over 785.155 d, white noise 11630 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.972002 d | 2516 | 0.611 | 6.024 | 54 | candidate |
| 9.365046 d | 6599 | 0.393 | 6.013 | 12 | residue |
| 8.348397 d | 2784 | 1.44 | 5.598 | 16 | candidate |
| 2.43695 d | 2417 | 0.683 | 5.495 | 43 | candidate |
| 3.533172 d | 2902 | 0.689 | 5.391 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-276 b subtracted; 5,150 points over 1162.57 d, white noise 465.3 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 10.5. Listed: 38.77559 d (8590 ppm, SNR 34.15, 2 transits); 41.60498 d (6406 ppm, SNR 29.91, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.77559 d | 8590 | 3.21 | 34.15 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 29, -10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.1σ; odd/even depths differ by 10.5σ (3662 and 10587 ppm): an eclipsing binary at 77.5512 d?) |
| 68.24688 d | 11570 | 2.43 | 33.37 | 1 |  (1 transit with data) |
| 41.60498 d | 6406 | 3.49 | 29.91 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 27, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 5.9σ (3533 and 7132 ppm): an eclipsing binary at 83.2100 d?) |
| 25.63364 d | 12930 | 0.723 | 29.26 | 0 | alias (0 transits with data) |
| 38.3062 d | 6753 | 2.94 | 28.07 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 30, -11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.4σ; odd/even depths differ by 9.4σ (7920 and 2024 ppm): an eclipsing binary at 76.6124 d?) |

![Periodogram, K2](figures/residual_k2.svg)

