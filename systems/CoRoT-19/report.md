# CoRoT-19

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 42821097 | 3 | 2 min | 46,296 | 2458468 to 2460689 |

## CoRoT-19 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | 17 | 7.3 | 0.07899 +0.00138 −0.00142 | 88.58 +0.96 −1.04 | 0.166 +0.115 −0.111 | 6.71 +0.11 −0.15 | 4.736 +0.062 −0.064 | 6239 +219 −223 | ok, 17 windows |

**All missions on one line:** 17 times over 6.1 yr; T0 2459333.845724 ± 0.002000, P 3.89713678 ± 9.0e-6 d; χ²ᵣ 2.771, scatter 12.33 min (median error 7.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1004 ± 951 ms/yr (ΔBIC -0.2583).

![O − C of CoRoT-19 b](figures/CoRoT-19_b_oc.svg)

![CoRoT-19 b folded, TESS](figures/CoRoT-19_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-19 b subtracted; 46,114 points over 2220.61 d, white noise 7786 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.99. Listed: 0.8976569 d (1613 ppm, SNR 9.067, 73 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8976569 d | 1613 | 1.64 | 9.067 | 73 | threshold |
| 0.6722152 d | 1300 | 1.49 | 8.154 | 98 | threshold (one transit deviates (epoch 3303, -8.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.324, 89% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 1.793121 d | 2048 | 1.34 | 7.575 | 36 | alias |
| 1.121039 d | 1477 | 1.61 | 7.349 | 58 | candidate |
| 2.016054 d | 1796 | 1.97 | 7.036 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

