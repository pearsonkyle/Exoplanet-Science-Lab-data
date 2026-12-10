# Gaia-1

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 11755687 | 3 | 30 min, 10 min, 2 min | 18,566 | 2458468 to 2460689 |

## Gaia-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 21 | 1.85 | 0.12428 +0.00142 −0.00149 | 86.15 +0.32 −0.27 | 0.635 +0.029 −0.034 | 9.46 +0.28 −0.26 | 2.297 +0.027 −0.027 | 15446 +355 −367 | ok, 21 windows |

**All missions on one line:** 21 times over 6.1 yr; T0 2459653.066882 ± 0.000297, P 3.05252840 ± 1.0e-6 d; χ²ᵣ 1.085, scatter 2.228 min (median error 1.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): -101.2 ± 119 ms/yr (ΔBIC 2.254).

![O − C of Gaia-1 b](figures/Gaia-1_b_oc.svg)

![Gaia-1 b folded, TESS](figures/Gaia-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Gaia-1 b subtracted; 18,448 points over 2220.56 d, white noise 2393 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.87127 d | 1961 | 2.41 | 6.62 | 5 | candidate |
| 9.604172 d | 1639 | 2.71 | 6.305 | 6 | candidate |
| 33.97734 d | 3148 | 1.32 | 5.983 | 3 | candidate |
| 4.760066 d | 2563 | 0.541 | 5.906 | 9 | candidate |
| 2.809853 d | 1077 | 1.35 | 5.749 | 23 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

