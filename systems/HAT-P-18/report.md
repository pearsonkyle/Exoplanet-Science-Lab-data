# HAT-P-18

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21744120 | 3 | 2 min | 39,719 | 2458984 to 2460480 |

## HAT-P-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 0.771 | 0.13440 +0.00226 −0.00209 | 88.97 +0.51 −0.37 | 0.304 +0.095 −0.146 | 17.01 +0.47 −0.53 | 2.689 +0.021 −0.017 | 18064 +613 −559 | ok, 11 windows |

**All missions on one line:** 11 times over 4.1 yr; T0 2459490.483735 ± 0.000184, P 5.50802934 ± 1.5e-6 d; χ²ᵣ 1.191, scatter 0.8126 min (median error 0.771 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6299 ± 3250 ms/yr (ΔBIC -2.079).

![O − C of HAT-P-18 b](figures/HAT-P-18_b_oc.svg)

![HAT-P-18 b folded, TESS](figures/HAT-P-18_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-18 b subtracted; 39,503 points over 1495.98 d, white noise 2668 ppm; periods 0.5 to 35.594 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.48246 d | 1455 | 2.43 | 6.488 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 26.42278 d | 1404 | 2.43 | 6.269 | 3 | alias (single event: one transit carries 61% of the SNR²) |
| 11.6989 d | 1228 | 1.75 | 5.869 | 5 | candidate (single event: one transit carries 56% of the SNR²) |
| 22.14227 d | 969.5 | 2.79 | 5.448 | 4 | candidate |
| 4.149749 d | 444.4 | 4.13 | 5.368 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

