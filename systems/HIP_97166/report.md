# HIP 97166

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237222864 | 39 | 2 min | 619,107 | 2458683 to 2460663 |

## HIP 97166 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | 81 | 3.19 | 0.02995 +0.00035 −0.00032 | 87.18 +0.06 −0.07 | 0.811 +0.008 −0.008 | 23.17 +0.33 −0.35 | 1.602 +0.014 −0.012 | 897 +21 −19 | ok, not converged, 81 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 81 times over 5.4 yr; T0 2459627.943603 ± 0.000230, P 10.28889656 ± 3.8e-6 d; χ²ᵣ 0.9475, scatter 3.531 min (median error 3.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): 903.8 ± 445 ms/yr (ΔBIC 0.2653).

![O − C of HIP 97166 b](figures/HIP_97166_b_oc.svg)

![HIP 97166 b folded, TESS](figures/HIP_97166_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 97166 b subtracted; 616,320 points over 1979.43 d, white noise 663.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.23431 d | 102.9 | 3.77 | 6.153 | 18 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 5, 7.3σ; another planet's transit or a gap's edge?)) |
| 39.79283 d | 154.3 | 1.64 | 5.949 | 19 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.70636 d | 182.2 | 2.37 | 5.8 | 9 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 10, 5.4σ; another planet's transit or a gap's edge?)) |
| 79.58572 d | 259.5 | 1.28 | 5.693 | 8 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?)) |
| 75.17062 d | 96.54 | 4.78 | 5.668 | 14 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 8.2) |

![Periodogram, TESS](figures/residual_tess.svg)

