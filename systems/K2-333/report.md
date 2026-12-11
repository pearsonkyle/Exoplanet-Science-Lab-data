# K2-333

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 330690135 | 5 | 2 min, 3 min | 63,039 | 2459500 to 2461063 |
| K2 | ktwo211647930 | 1 | 29 min | 3,373 | 2458096 to 2458175 |

## K2-333 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 6.87 | 0.04773 +0.00142 −0.00140 | 88.71 +0.35 −0.25 | 0.479 +0.074 −0.114 | 21.24 +1.03 −0.88 | 4.943 +0.122 −0.103 | 2278 +138 −131 | ok, 6 windows |
| K2 | 5 | 4 | 2.13 | 0.04531 +0.00064 −0.00063 | 88.75 +0.29 −0.25 | 0.467 +0.068 −0.091 | 21.31 +1.03 −0.85 | 4.943 +0.055 −0.052 | 2053 +58 −57 | ok, 4 windows |

**All missions on one line:** 10 times over 5.9 yr; T0 2458304.032484 ± 0.001040, P 14.75988132 ± 3.1e-5 d; χ²ᵣ 2.481, scatter 9.648 min (median error 5.69 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5661 ± 5310 ms/yr (ΔBIC -0.5169).

![O − C of K2-333 b](figures/K2-333_b_oc.svg)

![K2-333 b folded, TESS](figures/K2-333_b_tess_fold.svg)

![K2-333 b folded, K2](figures/K2-333_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-333 b subtracted; 62,799 points over 1562.58 d, white noise 2566 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.25685 d | 863.8 | 2.13 | 6.043 | 7 | candidate |
| 18.36937 d | 962.5 | 2.25 | 5.823 | 5 | candidate |
| 10.72513 d | 751.2 | 2.23 | 5.743 | 8 | candidate |
| 4.85406 d | 413.5 | 3.68 | 5.73 | 17 | alias |
| 36.75486 d | 1057 | 2.73 | 5.516 | 3 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-333 b subtracted; 3,249 points over 79.4123 d, white noise 90.86 ppm; periods 0.5 to 39.706 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.79661 d | 2620 | 0.926 | 11.09 | 0 |  (0 transits with data) |
| 29.36468 d | 3833 | 0.641 | 11.06 | 0 |  (0 transits with data) |
| 37.21847 d | 2376 | 0.979 | 11.01 | 0 |  (0 transits with data) |
| 9.060873 d | 1384 | 0.227 | 9.943 | 0 |  (0 transits with data) |
| 25.04501 d | 242.2 | 5.47 | 8.133 | 4 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 3, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

