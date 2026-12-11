# HIP 116454

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422618449 | 3 | 2 min | 41,014 | 2459448 to 2460828 |

## HIP 116454 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 2.75 | 0.03006 +0.00091 −0.00089 | 89.01 +0.51 −0.38 | 0.308 +0.105 −0.152 | 22.68 +0.70 −0.75 | 2.418 +0.053 −0.042 | 903 +55 −53 | ok, 5 windows |

**All missions on one line:** 5 times over 3.7 yr; T0 2460292.795274 ± 0.000900, P 9.10039749 ± 1.6e-5 d; χ²ᵣ 0.4509, scatter 1.87 min (median error 2.75 min). No flag.

![O − C of HIP 116454 b](figures/HIP_116454_b_oc.svg)

![HIP 116454 b folded, TESS](figures/HIP_116454_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 116454 b subtracted; 40,821 points over 1380.46 d, white noise 769.3 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.93031 d | 947.1 | 5.01 | 12.21 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 24.57862 d | 928.8 | 3.85 | 12.18 | 2 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 5.5σ (2298 and 810 ppm): an eclipsing binary at 49.1572 d?) |
| 38.40409 d | 931.5 | 3.85 | 12.18 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 26.71589 d | 932.9 | 3.85 | 12.18 | 2 | alias (single event: one transit carries 50% of the SNR²; odd/even depths differ by 5.5σ (2294 and 810 ppm): an eclipsing binary at 53.4318 d?) |
| 34.13714 d | 917.2 | 4.61 | 12.17 | 2 | alias (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

