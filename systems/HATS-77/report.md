# HATS-77

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 11561667 | 5 | 2 min | 78,362 | 2458545 to 2461074 |

## HATS-77 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 33 | 4.18 | 0.18764 +0.00355 −0.00408 | 88.48 +0.43 −0.30 | 0.320 +0.060 −0.089 | 12.09 +0.15 −0.16 | 2.236 +0.029 −0.028 | 35208 +1346 −1516 | ok, 33 windows |

**All missions on one line:** 33 times over 6.9 yr; T0 2460078.419370 ± 0.000495, P 3.08762515 ± 1.6e-6 d; χ²ᵣ 0.9603, scatter 5.277 min (median error 4.18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13.64 ± 154 ms/yr (ΔBIC 3.489).

![O − C of HATS-77 b](figures/HATS-77_b_oc.svg)

![HATS-77 b folded, TESS](figures/HATS-77_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-77 b subtracted; 78,033 points over 2529.07 d, white noise 29630 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.669686 d | 11630 | 0.599 | 6.542 | 18 | candidate |
| 31.55742 d | 14500 | 1.89 | 6.095 | 3 | alias |
| 69.1833 d | 14610 | 1.89 | 6.062 | 3 | candidate |
| 3.082272 d | 5344 | 0.769 | 4.996 | 38 | residue |
| 1.497263 d | 5494 | 0.353 | 4.869 | 74 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

