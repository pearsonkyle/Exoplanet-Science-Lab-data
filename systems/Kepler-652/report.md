# Kepler-652

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158660814 | 11 | 30 min, 10 min, 2 min | 84,361 | 2458683 to 2460559 |
| Kepler | kplr009702072 | 17 | 29 min, 59 s | 91,075 | 2454965 to 2456424 |

## Kepler-652 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| Kepler | 311 | 309 | 4.81 | 0.02697 +0.00031 −0.00032 | 87.97 +0.36 −0.34 | 0.467 +0.058 −0.070 | 13.16 +0.45 −0.45 | 2.222 +0.017 −0.018 | 727 +17 −17 | ok, not converged, 309 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 309 times over 4.0 yr; T0 2455662.363802 ± 0.000194, P 4.18200237 ± 1.9e-6 d; χ²ᵣ 1.049, scatter 5.269 min (median error 4.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): -605.1 ± 325 ms/yr (ΔBIC 2.101).

![O − C of Kepler-652 b](figures/Kepler-652_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-652 b folded, Kepler](figures/Kepler-652_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-652 b subtracted; 83,892 points over 1875.84 d, white noise 6318 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.2686 d | 8988 | 4.12 | 6.46 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 57.79945 d | 8561 | 3.5 | 6.45 | 5 | candidate |
| 94.64669 d | 10200 | 4.4 | 6.389 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 23.79664 d | 4181 | 5.11 | 6.253 | 11 | candidate |
| 67.19188 d | 6524 | 5.2 | 5.428 | 3 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-652 b subtracted; 90,789 points over 1459.45 d, white noise 133.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.22523 d | 100 | 4.59 | 7.044 | 14 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (148 and 61 ppm): an eclipsing binary at 160.4505 d?) |
| 8.999139 d | 24.76 | 5.28 | 6.412 | 146 | alias (inconsistent depths: χ²/dof 1.6) |
| 1.875019 d | 40.2 | 0.46 | 6.361 | 11 | alias |
| 2.337771 d | 37.19 | 0.582 | 5.957 | 8 | alias |
| 4.675851 d | 29.16 | 1.95 | 5.918 | 275 | alias (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

