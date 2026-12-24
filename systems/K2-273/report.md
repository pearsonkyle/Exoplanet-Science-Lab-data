# K2-273

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175233369 | 1 | 2 min | 14,630 | 2460262 to 2460286 |
| K2 | ktwo211919004 | 3 | 29 min | 9,128 | 2457140 to 2458302 |

## K2-273 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| K2 | 17 | 17 | 4.81 | 0.03382 +0.00030 −0.00029 | 89.91 +0.06 −0.09 | 0.032 +0.031 −0.022 | 20.90 +0.14 −0.11 | 4.426 +0.023 −0.029 | 1144 +20 −19 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.1 yr; T0 2457664.755123 ± 0.002070, P 11.71954358 ± 4.7e-5 d; χ²ᵣ 6.081, scatter 19.2 min (median error 4.81 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 50870 ± 26300 ms/yr (ΔBIC -19.87).

![O − C of K2-273 b](figures/K2-273_b_oc.svg)

![K2-273 b folded, K2](figures/K2-273_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-273 b subtracted; 14,559 points over 23.3563 d, white noise 5413 ppm; periods 0.5 to 11.678 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.612245 d | 3396 | 0.509 | 5.077 | 6 | candidate |
| 1.738688 d | 2897 | 0.379 | 5.06 | 11 | candidate |
| 3.258842 d | 2319 | 1.3 | 4.967 | 5 | candidate |
| 2.363718 d | 2218 | 0.715 | 4.825 | 9 | alias |
| 5.351004 d | 3348 | 0.924 | 4.808 | 3 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-273 b subtracted; 8,956 points over 1162.71 d, white noise 129.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.2. Listed: 71.51932 d (4274 ppm, SNR 54.91, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.51932 d | 4274 | 1.97 | 54.91 | 2 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 14, -9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.9σ; odd/even depths differ by 13.2σ (5060 and 2971 ppm): an eclipsing binary at 143.0386 d?; odd/even transits offset by -3.9 min (4.1σ): an eccentric eclipsing binary at 143.0386 d?) |
| 79.67115 d | 4420 | 2.95 | 52.92 | 1 | alias (1 transit with data) |
| 97.55824 d | 4885 | 2.38 | 52.56 | 1 | alias (1 transit with data) |
| 56.44352 d | 4473 | 2.86 | 52.36 | 1 | alias (1 transit with data) |
| 70.18285 d | 5253 | 0.985 | 39.27 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
