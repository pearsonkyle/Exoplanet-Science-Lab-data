# TOI-1249

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232976128 | 9 | 2 min | 139,735 | 2458683 to 2460395 |

## TOI-1249 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 11 | 8 | 0.03190 +0.00092 −0.00082 | 88.38 +0.14 −0.13 | 0.678 +0.035 −0.039 | 23.94 +0.83 −0.71 | 3.247 +0.098 −0.098 | 1018 +60 −52 | ok, 11 windows |

**All missions on one line:** 11 times over 4.6 yr; T0 2459335.256650 ± 0.001900, P 13.07906520 ± 5.0e-5 d; χ²ᵣ 1.329, scatter 10.59 min (median error 8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4987 ± 5550 ms/yr (ΔBIC 1.326).

![O − C of TOI-1249 b](figures/TOI-1249_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 668.5 m/s, mass < 7.894 M Jup (95%), e held. The catalogue: K 3.2 m/s, 0.03744159 M Jup, e 0.

![TOI-1249 b folded, TESS](figures/TOI-1249_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1249 b subtracted; 139,152 points over 1711.39 d, white noise 1141 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.01445 d | 580.4 | 6.1 | 8.082 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 82.53062 d | 593 | 5.2 | 7.556 | 3 | candidate (single event: one transit carries 77% of the SNR²) |
| 41.0564 d | 372.3 | 4.02 | 7.048 | 5 | candidate (single event: one transit carries 58% of the SNR²) |
| 67.11114 d | 584.6 | 4.33 | 7.033 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 63.43252 d | 404.7 | 6.1 | 7.015 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 3, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (115 and 586 ppm): an eclipsing binary at 126.8650 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

