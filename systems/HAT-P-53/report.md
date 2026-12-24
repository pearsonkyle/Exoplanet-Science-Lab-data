# HAT-P-53

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 189380158 | 2 | 30 min, 2 min | 13,744 | 2458765 to 2460636 |

## HAT-P-53 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 19 | 2.83 | 0.11174 +0.00155 −0.00155 | 87.66 +1.51 −1.62 | 0.241 +0.146 −0.154 | 5.90 +0.16 −0.29 | 2.778 +0.040 −0.034 | 12485 +349 −344 | ok, 19 windows |

**All missions on one line:** 19 times over 5.1 yr; T0 2460298.028198 ± 0.000427, P 1.96162149 ± 1.2e-6 d; χ²ᵣ 0.8804, scatter 3.166 min (median error 2.83 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3292 ± 4000 ms/yr (ΔBIC 2.266).

![O − C of HAT-P-53 b](figures/HAT-P-53_b_oc.svg)

![HAT-P-53 b folded, TESS](figures/HAT-P-53_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-53 b subtracted; 13,624 points over 1871.3 d, white noise 6388 ppm; periods 0.5 to 29.143 d; the periodogram's noise floor is SNR 82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.24012 d | 264100 | 0.49 | 118.8 | 0 | variability (0 transits with data) |
| 16.28085 d | 264200 | 0.49 | 118.6 | 0 | variability (0 transits with data) |
| 14.82323 d | 264100 | 0.49 | 118.6 | 0 | variability (0 transits with data) |
| 15.29222 d | 3099000 | 0.49 | 118.5 | 0 | variability (0 transits with data) |
| 15.7089 d | 1988000 | 0.49 | 118.5 | 0 | variability (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)
