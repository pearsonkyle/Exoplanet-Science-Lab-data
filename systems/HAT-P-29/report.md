# HAT-P-29

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250707118 | 3 | 30 min, 2 min | 32,207 | 2458791 to 2460636 |

## HAT-P-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 1.64 | 0.08748 +0.00140 −0.00109 | 88.77 +0.82 −1.01 | 0.237 +0.167 −0.157 | 11.47 +0.28 −0.65 | 3.918 +0.047 −0.038 | 7654 +248 −190 | ok, 9 windows |

**All missions on one line:** 9 times over 5.0 yr; T0 2459953.697664 ± 0.000478, P 5.72336426 ± 4.8e-6 d; χ²ᵣ 1.374, scatter 1.866 min (median error 1.64 min). No flag.

Period change (not significant): -556.1 ± 438 ms/yr (ΔBIC -0.01938).

![O − C of HAT-P-29 b](figures/HAT-P-29_b_oc.svg)

![HAT-P-29 b folded, TESS](figures/HAT-P-29_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-29 b subtracted; 32,034 points over 1845.3 d, white noise 2163 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.3904 d | 661.6 | 0.5 | 6.44 | 31 | candidate |
| 8.282758 d | 459.6 | 5.43 | 6.139 | 8 | alias (one transit deviates (epoch 2, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 0.6952066 d | 318.1 | 0.873 | 5.769 | 62 | alias |
| 1.18827 d | 214 | 3.22 | 5.768 | 56 | alias |
| 3.122947 d | 574.8 | 1.11 | 5.671 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

