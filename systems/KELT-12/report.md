# KELT-12

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 116242971 | 6 | 2 min | 101,624 | 2458984 to 2460506 |

## KELT-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 29 | 1.4 | 0.07004 +0.00047 −0.00042 | 86.19 +0.53 −0.54 | 0.444 +0.049 −0.052 | 6.69 +0.17 −0.18 | 5.623 +0.025 −0.022 | 4905 +66 −58 | ok, 29 windows |

**All missions on one line:** 29 times over 4.1 yr; T0 2459664.887712 ± 0.000256, P 5.03162765 ± 2.2e-6 d; χ²ᵣ 1.932, scatter 2.042 min (median error 1.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -221.3 ± 348 ms/yr (ΔBIC 2.586).

![O − C of KELT-12 b](figures/KELT-12_b_oc.svg)

![KELT-12 b folded, TESS](figures/KELT-12_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-12 b subtracted; 101,228 points over 1522.66 d, white noise 1087 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.49211 d | 567.2 | 8.25 | 7.333 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 76.98423 d | 565.7 | 8.25 | 7.314 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 68.80238 d | 885.3 | 6.99 | 7.217 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 90.30313 d | 880.4 | 6.99 | 7.212 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 80.26945 d | 880.4 | 6.99 | 7.212 | 2 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

