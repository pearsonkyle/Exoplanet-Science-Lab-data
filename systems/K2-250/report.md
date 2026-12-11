# K2-250

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98591691 | 4 | 30 min, 2 min | 41,448 | 2458571 to 2460798 |
| K2 | ktwo228748826 | 1 | 29 min | 2,398 | 2457583 to 2457652 |

## K2-250 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| K2 | 14 | 13 | 7.85 | 0.03160 +0.00102 −0.00106 | 87.79 +0.41 −0.36 | 0.532 +0.068 −0.085 | 12.46 +0.50 −0.48 | 2.462 +0.089 −0.087 | 998 +66 −66 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 0.2 yr; T0 2457620.258097 ± 0.001500, P 4.01385251 ± 3.0e-4 d; χ²ᵣ 0.6119, scatter 7.778 min (median error 7.85 min). No flag.

No period stands out in the O − C.

![O − C of K2-250 b](figures/K2-250_b_oc.svg)

![K2-250 b folded, K2](figures/K2-250_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-250 b subtracted; 41,275 points over 2227.37 d, white noise 7810 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.29749 d | 268100 | 1.38 | 94 | 1 | threshold (1 transit with data) |
| 40.40558 d | 261100 | 1.63 | 93.51 | 1 | threshold (1 transit with data) |
| 34.63394 d | 293100 | 0.742 | 81.11 | 0 | threshold (0 transits with data) |
| 48.48752 d | 294700 | 0.742 | 81.1 | 0 | threshold (0 transits with data) |
| 46.38126 d | 69010 | 1.26 | 48.84 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 70.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 80.9σ; odd/even depths differ by 80.8σ (5702 and 274711 ppm): an eclipsing binary at 92.7625 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-250 b subtracted; 2,332 points over 69.039 d, white noise 231.4 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.58308 d | 3338 | 0.718 | 9.065 | 0 |  (0 transits with data) |
| 15.8194 d | 3459 | 0.682 | 9.06 | 0 |  (0 transits with data) |
| 13.76581 d | 1896 | 0.936 | 8.399 | 0 |  (0 transits with data) |
| 14.27772 d | 1490 | 0.943 | 7.682 | 0 |  (0 transits with data) |
| 23.06428 d | 2854 | 1.68 | 7.636 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

