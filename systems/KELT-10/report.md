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

**TESS:** KELT-10 b subtracted; 44,795 points over 1077.84 d, white noise 1179 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 6.81. Listed: 37.23015 d (4020 ppm, SNR 22.53, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.51282 d | 3611 | 12 | 23.61 | 2 | alias (single event: one transit carries 97% of the SNR²) |
| 40.5694 d | 3971 | 12.4 | 23.55 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 27.04653 d | 4184 | 10.8 | 23.52 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 15.5σ (3537 and 665 ppm): an eclipsing binary at 54.0931 d?; odd/even transits offset by 249.5 min (5.5σ): an eccentric eclipsing binary at 54.0931 d?) |
| 29.78276 d | 3146 | 6.62 | 22.57 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 15.8σ (4162 and 631 ppm): an eclipsing binary at 59.5655 d?) |
| 32.37404 d | 4008 | 6.62 | 22.53 | 2 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 15.8σ (4159 and 631 ppm): an eclipsing binary at 64.7481 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
