# HAT-P-49

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 99224131 | 5 | 30 min, 2 min | 69,081 | 2458683 to 2460559 |

## HAT-P-49 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 42 | 0.998 | 0.08146 +0.00030 −0.00031 | 85.24 +0.50 −0.45 | 0.409 +0.032 −0.037 | 4.93 +0.08 −0.08 | 4.223 +0.014 −0.014 | 6636 +49 −51 | ok, not converged, 42 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 42 times over 5.1 yr; T0 2459987.468584 ± 0.000124, P 2.69155652 ± 6.2e-7 d; χ²ᵣ 1.242, scatter 1.232 min (median error 0.998 min). No flag.

No period stands out in the O − C.

Period change (not significant): 33.67 ± 68.9 ms/yr (ΔBIC 3.441).

![O − C of HAT-P-49 b](figures/HAT-P-49_b_oc.svg)

![HAT-P-49 b folded, TESS](figures/HAT-P-49_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-49 b subtracted; 68,762 points over 1875.82 d, white noise 1138 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.33522 d | 684 | 8.2 | 6.656 | 3 | candidate |
| 3.995737 d | 294.3 | 2.28 | 6.348 | 28 | candidate |
| 17.97983 d | 548.7 | 3.06 | 5.992 | 6 | candidate |
| 6.156238 d | 310.3 | 2.46 | 5.979 | 21 | candidate |
| 12.6212 d | 426.3 | 2.85 | 5.714 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

