# KELT-10

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269217040 | 3 | 2 min | 45,010 | 2460127 to 2461205 |

## KELT-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 0.479 | 0.11683 +0.00054 −0.00052 | 88.78 +0.57 −0.38 | 0.201 +0.060 −0.092 | 9.44 +0.12 −0.12 | 3.712 +0.011 −0.011 | 13650 +127 −122 | ok, 16 windows |

**All missions on one line:** 16 times over 2.9 yr; T0 2460753.855168 ± 0.000133, P 4.16625639 ± 1.3e-6 d; χ²ᵣ 2.491, scatter 0.8578 min (median error 0.479 min). No flag.

No period stands out in the O − C.

Period change (not significant): -156.6 ± 311 ms/yr (ΔBIC 2.141).

![O − C of KELT-10 b](figures/KELT-10_b_oc.svg)

![KELT-10 b folded, TESS](figures/KELT-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-10 b subtracted; 44,785 points over 1077.84 d, white noise 1178 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 6.76. Listed: 40.56941 d (3317 ppm, SNR 22.96, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.51189 d | 3459 | 9.08 | 23.01 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 27.04585 d | 3472 | 9.08 | 23.01 | 2 | alias (single event: one transit carries 98% of the SNR²; odd/even depths differ by 16.8σ (4328 and 659 ppm): an eclipsing binary at 54.0917 d?) |
| 40.56941 d | 3317 | 9.08 | 22.96 | 2 | candidate (single event: one transit carries 97% of the SNR²) |
| 29.78276 d | 3146 | 6.62 | 22.21 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 15.6σ (4162 and 631 ppm): an eclipsing binary at 59.5655 d?) |
| 32.37404 d | 4007 | 6.62 | 22.16 | 2 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 15.6σ (4158 and 630 ppm): an eclipsing binary at 64.7481 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

