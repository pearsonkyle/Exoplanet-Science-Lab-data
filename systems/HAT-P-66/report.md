# HAT-P-66

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137881699 | 3 | 2 min | 43,682 | 2458870 to 2460367 |

## HAT-P-66 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 3.4 | 0.08740 +0.00093 −0.00098 | 88.02 +1.37 −1.59 | 0.178 +0.133 −0.123 | 5.15 +0.08 −0.16 | 4.768 +0.041 −0.038 | 7638 +163 −170 | ok, 20 windows |

**All missions on one line:** 20 times over 4.1 yr; T0 2459443.284931 ± 0.000516, P 2.97208739 ± 2.5e-6 d; χ²ᵣ 0.7409, scatter 3.481 min (median error 3.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): 36.83 ± 413 ms/yr (ΔBIC 2.988).

![O − C of HAT-P-66 b](figures/HAT-P-66_b_oc.svg)

![HAT-P-66 b folded, TESS](figures/HAT-P-66_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-66 b subtracted; 43,512 points over 1497.01 d, white noise 4427 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.19629 d | 1144 | 7.94 | 7.551 | 5 | candidate |
| 6.527581 d | 1431 | 1.75 | 6.238 | 9 | candidate |
| 10.06056 d | 1327 | 2.69 | 6.114 | 7 | candidate |
| 6.375448 d | 1176 | 2.31 | 5.862 | 9 | candidate |
| 2.801764 d | 1156 | 1.04 | 5.717 | 22 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

