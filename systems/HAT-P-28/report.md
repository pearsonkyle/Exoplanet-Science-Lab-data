# HAT-P-28

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 53728859 | 2 | 2 min | 32,776 | 2459853 to 2460610 |

## HAT-P-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 1.54 | 0.11440 +0.00142 −0.00131 | 88.19 +0.99 −0.77 | 0.286 +0.107 −0.151 | 8.73 +0.26 −0.31 | 3.204 +0.032 −0.026 | 13088 +327 −297 | ok, 14 windows |

**All missions on one line:** 14 times over 2.1 yr; T0 2460163.358304 ± 0.000280, P 3.25721236 ± 2.5e-6 d; χ²ᵣ 0.7756, scatter 1.279 min (median error 1.54 min). No flag.

No period stands out in the O − C.

Period change (not significant): -12860 ± 9210 ms/yr (ΔBIC 0.6881).

![O − C of HAT-P-28 b](figures/HAT-P-28_b_oc.svg)

![HAT-P-28 b folded, TESS](figures/HAT-P-28_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-28 b subtracted; 32,620 points over 756.947 d, white noise 3731 ppm; periods 0.5 to 35.594 d; the periodogram's noise floor is SNR 4.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.812617 d | 1185 | 0.508 | 5.202 | 25 | candidate |
| 0.8401409 d | 745.4 | 0.565 | 5.145 | 56 | candidate |
| 5.231474 d | 709.5 | 4.07 | 5.051 | 10 | candidate |
| 2.315134 d | 1174 | 0.607 | 5.051 | 20 | alias |
| 0.860682 d | 816.7 | 0.478 | 5.036 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

