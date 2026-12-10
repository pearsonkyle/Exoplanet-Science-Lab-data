# DS Tuc A

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 410214986 | 10 | 2 min | 157,908 | 2458325 to 2461205 |

## DS Tuc A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 23 | 8.48 | 0.06179 +0.00155 −0.00140 | 88.73 +0.44 −0.34 | 0.388 +0.086 −0.126 | 17.54 +0.64 −0.66 | 3.504 +0.070 −0.067 | 3818 +194 −172 | ok, 23 windows |

**All missions on one line:** 23 times over 7.8 yr; T0 2460277.342541 ± 0.002960, P 8.13821467 ± 2.3e-5 d; χ²ᵣ 12.46, scatter 46.74 min (median error 8.48 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1001 ± 2010 ms/yr (ΔBIC 0.03733).

![O − C of DS Tuc A b](figures/DS_Tuc_A_b_oc.svg)

![DS Tuc A b folded, TESS](figures/DS_Tuc_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** DS Tuc A b subtracted; 156,850 points over 2879.19 d, white noise 504.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.59969 d | 8940 | 4.39 | 12.56 | 4 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 42, -4.7σ; another planet's transit or a gap's edge?)) |
| 75.47829 d | 8834 | 5.66 | 12.07 | 3 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 37, -3.3σ; another planet's transit or a gap's edge?)) |
| 94.34555 d | 10430 | 6.69 | 11.92 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 73.39426 d | 10180 | 4.39 | 11.86 | 3 | alias (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.1σ (12423 and 7127 ppm): an eclipsing binary at 146.7885 d?; secondary eclipse at phase 0.338, 57% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 83.40135 d | 10060 | 4.78 | 11.72 | 2 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

