# KELT-16

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 236445129 | 3 | 2 min | 46,050 | 2458711 to 2459824 |

## KELT-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | 67 | 1.08 | 0.10953 +0.00068 −0.00071 | 83.60 +1.31 −0.98 | 0.355 +0.048 −0.068 | 3.18 +0.06 −0.05 | 2.508 +0.012 −0.012 | 11996 +150 −155 | ok, 67 windows |

**All missions on one line:** 67 times over 3.0 yr; T0 2459344.148435 ± 0.000094, P 0.96899235 ± 2.1e-7 d; χ²ᵣ 1.034, scatter 1.112 min (median error 1.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): -20.03 ± 45.3 ms/yr (ΔBIC 4.003).

![O − C of KELT-16 b](figures/KELT-16_b_oc.svg)

![KELT-16 b folded, TESS](figures/KELT-16_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-16 b subtracted; 45,887 points over 1112.86 d, white noise 2709 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7859729 d | 415.1 | 1.71 | 6.271 | 82 | alias |
| 1.178938 d | 429.8 | 2.73 | 6.228 | 56 | unstable |
| 0.589475 d | 338.2 | 1.84 | 6.097 | 112 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (160 and 512 ppm): an eclipsing binary at 1.1789 d?) |
| 1.568551 d | 511.6 | 1.81 | 5.513 | 40 | alias |
| 1.457423 d | 502.3 | 1.56 | 5.3 | 44 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

