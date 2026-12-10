# HAT-P-2

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 39903405 | 6 | 2 min | 93,711 | 2458956 to 2460480 |

## HAT-P-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 0.495 | 0.06956 +0.00023 −0.00022 | 86.43 +0.24 −0.17 | 0.446 +0.017 −0.024 | 9.08 +0.12 −0.08 | 4.272 +0.007 −0.009 | 4839 +33 −31 | ok, not converged, 25 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 25 times over 4.2 yr; T0 2459705.487553 ± 0.000090, P 5.63346800 ± 8.2e-7 d; χ²ᵣ 1.644, scatter 0.7901 min (median error 0.495 min). No flag.

No period stands out in the O − C.

Period change (not significant): 66.89 ± 128 ms/yr (ΔBIC 2.767).

![O − C of HAT-P-2 b](figures/HAT-P-2_b_oc.svg)

![HAT-P-2 b folded, TESS](figures/HAT-P-2_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-2 b subtracted; 93,302 points over 1523.84 d, white noise 437.1 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.51362 d | 179.6 | 5.42 | 5.12 | 10 | candidate (single event: one transit carries 53% of the SNR²) |
| 6.757336 d | 139.6 | 3.31 | 5.074 | 21 | alias (single event: one transit carries 50% of the SNR²) |
| 4.707926 d | 106.2 | 3.76 | 4.81 | 31 | residue |
| 18.08603 d | 218.7 | 3.93 | 4.729 | 7 | candidate (single event: one transit carries 69% of the SNR²) |
| 23.49307 d | 203.6 | 6.32 | 4.517 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

