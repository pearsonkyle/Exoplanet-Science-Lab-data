# HAT-P-34

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 278348461 | 5 | 2 min, 10 min | 69,770 | 2458683 to 2460533 |

## HAT-P-34 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 21 | 0.774 | 0.08130 +0.00039 −0.00033 | 88.74 +0.85 −1.01 | 0.153 +0.115 −0.103 | 9.91 +0.10 −0.23 | 3.509 +0.012 −0.012 | 6609 +63 −53 | ok, 21 windows |

**All missions on one line:** 21 times over 5.0 yr; T0 2459646.492482 ± 0.000146, P 5.45264706 ± 1.4e-6 d; χ²ᵣ 1.547, scatter 0.9219 min (median error 0.774 min). No flag.

No period stands out in the O − C.

Period change (not significant): 15.74 ± 130 ms/yr (ΔBIC 3.022).

![O − C of HAT-P-34 b](figures/HAT-P-34_b_oc.svg)

![HAT-P-34 b folded, TESS](figures/HAT-P-34_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-34 b subtracted; 69,489 points over 1849.78 d, white noise 1068 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 5.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.513368 d | 224.2 | 3.65 | 5.591 | 19 | unstable |
| 64.84629 d | 656.7 | 2.62 | 5.539 | 3 | alias |
| 9.389045 d | 426.6 | 0.922 | 5.361 | 13 | candidate |
| 2.865198 d | 166 | 2.24 | 5.103 | 42 | alias |
| 8.518928 d | 298.5 | 1.5 | 5.027 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

