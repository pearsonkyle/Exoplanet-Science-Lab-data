# HATS-18

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14614418 | 6 | 2 min | 95,672 | 2458572 to 2461125 |

## HATS-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 161 | 160 | 2.04 | 0.13462 +0.00095 −0.00090 | 87.74 +1.45 −1.62 | 0.151 +0.103 −0.096 | 3.81 +0.04 −0.07 | 1.921 +0.011 −0.011 | 18123 +257 −241 | ok, not converged, 160 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 160 times over 7.0 yr; T0 2460154.738416 ± 0.000112, P 0.83784380 ± 1.0e-7 d; χ²ᵣ 0.8208, scatter 1.885 min (median error 2.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): 15.65 ± 9.61 ms/yr (ΔBIC 2.421).

![O − C of HATS-18 b](figures/HATS-18_b_oc.svg)

![HATS-18 b folded, TESS](figures/HATS-18_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-18 b subtracted; 95,299 points over 2552.81 d, white noise 8668 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8378407 d | 768.3 | 4.25 | 10.14 | 161 | residue (inconsistent depths: χ²/dof 1.5) |
| 62.69713 d | 4027 | 7.22 | 8.566 | 3 | candidate |
| 2.513526 d | 917.7 | 4.51 | 7.328 | 54 | residue |
| 1.675692 d | 833.7 | 3.96 | 7.327 | 78 | residue |
| 73.75779 d | 6235 | 3.11 | 7.274 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

