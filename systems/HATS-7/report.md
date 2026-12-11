# HATS-7

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 220029715 | 4 | 2 min | 57,127 | 2458600 to 2460798 |

## HATS-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 25 | 4.72 | 0.06472 +0.00146 −0.00137 | 88.49 +0.90 −0.82 | 0.286 +0.134 −0.166 | 10.77 +0.40 −0.51 | 2.315 +0.038 −0.034 | 4189 +191 −176 | ok, 25 windows |

**All missions on one line:** 25 times over 6.0 yr; T0 2459716.795146 ± 0.000662, P 3.18531669 ± 3.0e-6 d; χ²ᵣ 0.9848, scatter 4.857 min (median error 4.72 min). No flag.

No period stands out in the O − C.

Period change (not significant): -78.9 ± 268 ms/yr (ΔBIC 3.132).

![O − C of HATS-7 b](figures/HATS-7_b_oc.svg)

![HATS-7 b folded, TESS](figures/HATS-7_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-7 b subtracted; 56,892 points over 2198.09 d, white noise 4187 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.67431 d | 793.8 | 0.652 | 5.212 | 49 | candidate |
| 36.9533 d | 1290 | 4.1 | 5.102 | 3 | candidate |
| 0.7831023 d | 698.7 | 0.369 | 5.043 | 105 | alias |
| 2.956187 d | 1047 | 0.61 | 5.026 | 28 | unstable |
| 0.6616203 d | 700.3 | 0.316 | 4.993 | 119 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

