# Kepler-888

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27531978 | 13 | 30 min, 10 min, 3 min, 2 min | 130,172 | 2458683 to 2460584 |
| Kepler | kplr011669125 | 17 | 29 min, 59 s | 115,439 | 2454954 to 2456424 |

## Kepler-888 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.83) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 10.1 | 0.01824 +0.00031 −0.00034 | 89.74 +0.09 −0.07 | 0.357 +0.085 −0.124 | 79.60 +3.04 −2.82 | 6.458 +0.090 −0.069 | 333 +11 −12 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.7 yr; T0 2455657.854198 ± 0.003370, P 70.69803717 ± 6.3e-4 d; χ²ᵣ 4.237, scatter 47.38 min (median error 10.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -122600 ± 103000 ms/yr (ΔBIC -3.289).

![O − C of Kepler-888 b](figures/Kepler-888_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the amplitude is not measured: K < 8224 m/s, mass < 184 M Jup (95%), e held.

![Kepler-888 b folded, Kepler](figures/Kepler-888_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-888 b subtracted; 129,484 points over 1900.97 d, white noise 4520 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.87432 d | 12440 | 0.701 | 12.06 | 3 | unstable (single event: one transit carries 75% of the SNR²) |
| 71.9966 d | 13360 | 0.549 | 11.25 | 3 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?)) |
| 86.29807 d | 15320 | 0.491 | 11.09 | 1 |  (1 transit with data) |
| 43.14898 d | 15270 | 0.452 | 10.94 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 62.32645 d | 12820 | 0.498 | 10.38 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, -3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-888 b subtracted; 115,117 points over 1470.42 d, white noise 115 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.21807 d | 44.92 | 1.49 | 6.311 | 106 | alias |
| 25.18692 d | 40.36 | 3.81 | 6.298 | 51 | alias (one transit deviates (epoch 39, 7.5σ; another planet's transit or a gap's edge?)) |
| 63.9924 d | 71.49 | 2.81 | 6.001 | 21 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 15, 6.9σ; another planet's transit or a gap's edge?)) |
| 4.225255 d | 36.01 | 0.725 | 5.941 | 9 | candidate |
| 6.353112 d | 52.05 | 0.535 | 5.923 | 5 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

