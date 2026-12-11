# KELT-2 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 97735908 | 7 | 2 min, 3 min | 89,578 | 2459474 to 2461063 |

## KELT-2 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 31 | 0.567 | 0.06811 +0.00021 −0.00020 | 87.52 +0.48 −0.43 | 0.278 +0.044 −0.052 | 6.43 +0.09 −0.09 | 5.066 +0.009 −0.009 | 4639 +29 −27 | ok, 31 windows |

**All missions on one line:** 31 times over 4.3 yr; T0 2459816.869929 ± 0.000084, P 4.11377604 ± 9.2e-7 d; χ²ᵣ 1.328, scatter 1.505 min (median error 0.567 min). No flag.

No period stands out in the O − C.

Period change (not significant): -929 ± 472 ms/yr (ΔBIC -1.721).

![O − C of KELT-2 A b](figures/KELT-2_A_b_oc.svg)

![KELT-2 A b folded, TESS](figures/KELT-2_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-2 A b subtracted; 89,136 points over 1588.77 d, white noise 442.9 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 147. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.69699 d | 452800 | 4.44 | 949 | 1 | threshold (1 transit with data; odd/even depths differ by 794.5σ (454 and 455299 ppm): an eclipsing binary at 53.3940 d?) |
| 96.27097 d | 108100 | 0.515 | 731.5 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -428.9σ; another planet's transit or a gap's edge?)) |
| 85.57419 d | 108100 | 0.515 | 731.5 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -428.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 531.2σ; odd/even depths differ by 544.6σ (168271 and 687 ppm): an eclipsing binary at 171.1484 d?) |
| 94.72013 d | 68540 | 0.811 | 657.9 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 474.6σ; another planet's transit or a gap's edge?)) |
| 84.19567 d | 68540 | 0.811 | 657.9 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 474.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 665.6σ; odd/even depths differ by 692.8σ (149156 and 357 ppm): an eclipsing binary at 168.3913 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

