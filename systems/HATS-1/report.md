# HATS-1

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219698950 | 6 | 2 min | 96,302 | 2458572 to 2461125 |

## HATS-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 38 | 0.846 | 0.12507 +0.00081 −0.00075 | 85.78 +0.17 −0.20 | 0.661 +0.018 −0.019 | 9.45 +0.11 −0.20 | 2.448 +0.010 −0.012 | 15642 +202 −188 | ok, not converged, 38 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 38 times over 7.0 yr; T0 2460128.362634 ± 0.000096, P 3.44645507 ± 3.6e-7 d; χ²ᵣ 0.7639, scatter 0.7217 min (median error 0.846 min). No flag.

No period stands out in the O − C.

Period change (not significant): 23.77 ± 33.7 ms/yr (ΔBIC 3.138).

![O − C of HATS-1 b](figures/HATS-1_b_oc.svg)

![HATS-1 b folded, TESS](figures/HATS-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-1 b subtracted; 95,924 points over 2553.41 d, white noise 2231 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.848082 d | 434.1 | 0.793 | 5.617 | 45 | unstable |
| 36.90887 d | 976.2 | 1.39 | 5.606 | 5 | candidate |
| 8.170243 d | 378.3 | 2.44 | 5.149 | 17 | candidate |
| 2.911629 d | 398.6 | 0.736 | 5.071 | 48 | alias |
| 5.252559 d | 497.4 | 0.835 | 5.005 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

