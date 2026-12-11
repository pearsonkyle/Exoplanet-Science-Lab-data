# KELT-15

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268644785 | 9 | 2 min | 147,628 | 2458492 to 2460747 |

## KELT-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | 62 | 0.791 | 0.09721 +0.00029 −0.00023 | 89.11 +0.58 −0.65 | 0.108 +0.077 −0.070 | 6.95 +0.03 −0.07 | 4.015 +0.008 −0.008 | 9449 +56 −46 | ok, 62 windows |

**All missions on one line:** 62 times over 6.2 yr; T0 2459636.141692 ± 0.000076, P 3.32946498 ± 3.2e-7 d; χ²ᵣ 1.153, scatter 0.8798 min (median error 0.791 min). No flag.

No period stands out in the O − C.

Period change (not significant): -71.81 ± 30.3 ms/yr (ΔBIC -2.347).

![O − C of KELT-15 b](figures/KELT-15_b_oc.svg)

![KELT-15 b folded, TESS](figures/KELT-15_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-15 b subtracted; 147,061 points over 2255.27 d, white noise 1456 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.07717 d | 503.4 | 6.94 | 8.286 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 90.32294 d | 473.8 | 9.72 | 7.81 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 72.25835 d | 473.8 | 9.72 | 7.81 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 80.28706 d | 472.9 | 9.72 | 7.807 | 3 | candidate (single event: one transit carries 64% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 4.0σ (123 and 605 ppm): an eclipsing binary at 160.5741 d?) |
| 32.71357 d | 246.9 | 6.66 | 5.7 | 8 | alias (one transit deviates (epoch 0, 2.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

