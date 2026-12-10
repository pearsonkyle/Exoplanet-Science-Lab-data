# HAT-P-32

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 292152376 | 2 | 30 min, 2 min | 20,226 | 2458791 to 2459910 |

## HAT-P-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 23 | 0.39 | 0.15075 +0.00053 −0.00045 | 88.78 +0.80 −0.78 | 0.099 +0.063 −0.065 | 5.38 +0.02 −0.04 | 3.111 +0.008 −0.009 | 22726 +160 −137 | ok, 23 windows |

**All missions on one line:** 23 times over 3.1 yr; T0 2459709.467038 ± 0.000074, P 2.15000812 ± 3.9e-7 d; χ²ᵣ 1.329, scatter 2.53 min (median error 0.39 min). No flag.

No period stands out in the O − C.

Period change (not significant): -347.2 ± 1170 ms/yr (ΔBIC 3.018).

![O − C of HAT-P-32 b](figures/HAT-P-32_b_oc.svg)

![HAT-P-32 b folded, TESS](figures/HAT-P-32_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-32 b subtracted; 20,126 points over 1119.31 d, white noise 493.6 ppm; periods 0.5 to 33.299 d; the periodogram's noise floor is SNR 3.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.459821 d | 523.3 | 0.8 | 5.654 | 19 | candidate |
| 1.548642 d | 448 | 1 | 5.31 | 18 | unstable |
| 3.796521 d | 749.2 | 0.93 | 5.256 | 7 | alias |
| 2.147857 d | 662.5 | 0.539 | 4.847 | 13 | residue |
| 3.98988 d | 629.8 | 0.945 | 4.402 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

