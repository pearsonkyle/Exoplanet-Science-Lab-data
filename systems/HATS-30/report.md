# HATS-30

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281459670 | 12 | 2 min, 3 min | 181,697 | 2458325 to 2461233 |

## HATS-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | 77 | 2.09 | 0.11937 +0.00083 −0.00088 | 86.76 +0.27 −0.30 | 0.502 +0.035 −0.034 | 8.89 +0.18 −0.19 | 2.739 +0.017 −0.016 | 14248 +199 −208 | ok, 77 windows |

**All missions on one line:** 77 times over 8.0 yr; T0 2459654.918558 ± 0.000175, P 3.17434980 ± 4.6e-7 d; χ²ᵣ 1.263, scatter 4.137 min (median error 2.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): -85.06 ± 51.2 ms/yr (ΔBIC 0.8555).

![O − C of HATS-30 b](figures/HATS-30_b_oc.svg)

![HATS-30 b folded, TESS](figures/HATS-30_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-30 b subtracted; 180,764 points over 2907.49 d, white noise 5620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.86479 d | 13960 | 3.73 | 17.78 | 2 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 31, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.2σ (19171 and 10791 ppm): an eclipsing binary at 177.7296 d?) |
| 96.46326 d | 18350 | 2.45 | 17.72 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 99.90838 d | 18240 | 2.45 | 17.72 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 95.24337 d | 19270 | 2.07 | 17.05 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 94.26215 d | 19360 | 2.66 | 16.82 | 2 | alias (single event: one transit carries 89% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

