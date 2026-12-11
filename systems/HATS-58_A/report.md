# HATS-58 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21113347 | 5 | 2 min | 80,911 | 2459308 to 2461125 |

## HATS-58 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 26 | 2.44 | 0.08893 +0.00082 −0.00105 | 84.79 +0.32 −0.27 | 0.717 +0.021 −0.027 | 7.91 +0.23 −0.17 | 3.353 +0.034 −0.033 | 7909 +147 −185 | ok, 26 windows |

**All missions on one line:** 26 times over 5.0 yr; T0 2460496.096562 ± 0.000380, P 4.21807731 ± 2.2e-6 d; χ²ᵣ 1.285, scatter 2.981 min (median error 2.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): -162.7 ± 331 ms/yr (ΔBIC 2.947).

![O − C of HATS-58 A b](figures/HATS-58_A_b_oc.svg)

![HATS-58 A b folded, TESS](figures/HATS-58_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-58 A b subtracted; 80,575 points over 1817.14 d, white noise 2555 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.12504 d | 1418 | 1.07 | 6.18 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 9.65286 d | 872.7 | 1.13 | 5.956 | 12 | candidate |
| 2.225865 d | 472.6 | 0.889 | 5.931 | 52 | candidate |
| 8.266757 d | 415.9 | 3.36 | 5.51 | 15 | candidate |
| 2.544343 d | 418.6 | 1 | 5.137 | 44 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

