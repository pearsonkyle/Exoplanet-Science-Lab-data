# HATS-29

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 201604954 | 5 | 2 min | 79,867 | 2458654 to 2461205 |

## HATS-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 21 | 5.94 | 0.13111 +0.00307 −0.00350 | 87.47 +0.63 −0.50 | 0.465 +0.075 −0.102 | 10.57 +0.46 −0.43 | 3.448 +0.068 −0.066 | 17190 +814 −906 | ok, 21 windows |

**All missions on one line:** 21 times over 7.0 yr; T0 2460638.358494 ± 0.001570, P 4.60587950 ± 8.7e-6 d; χ²ᵣ 3.45, scatter 11.78 min (median error 5.94 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -200.4 ± 770 ms/yr (ΔBIC 2.811).

![O − C of HATS-29 b](figures/HATS-29_b_oc.svg)

![HATS-29 b folded, TESS](figures/HATS-29_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-29 b subtracted; 79,499 points over 2550.57 d, white noise 3407 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 2.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.631853 d | 6743 | 6.49 | 12.99 | 185 | threshold |
| 1.2637 d | 7316 | 4.75 | 8.521 | 91 | alias (secondary eclipse at phase 0.496, 100% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 1.895549 d | 7110 | 5.44 | 7.265 | 60 | alias (secondary eclipse at phase 0.339, 99% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 2.527396 d | 6381 | 7.24 | 6.673 | 48 | alias |
| 3.159266 d | 6503 | 7.18 | 6.067 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

