# Kepler-676

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27776674 | 11 | 10 min, 3 min, 2 min | 117,168 | 2459391 to 2460584 |
| Kepler | kplr011923270 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-676 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | 104 | 8.06 | 0.04891 +0.00100 −0.00099 | 89.44 +0.31 −0.23 | 0.349 +0.116 −0.183 | 35.70 +1.65 −1.93 | 2.457 +0.045 −0.041 | 2392 +99 −96 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 104 times over 3.9 yr; T0 2455674.494531 ± 0.000558, P 11.59821534 ± 1.5e-5 d; χ²ᵣ 1.125, scatter 9.068 min (median error 8.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): 488.4 ± 2600 ms/yr (ΔBIC 4.605).

![O − C of Kepler-676 b](figures/Kepler-676_b_oc.svg)

**Velocities:** no velocities.

![Kepler-676 b folded, Kepler](figures/Kepler-676_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-676 b subtracted; 116,661 points over 1193.69 d, white noise 39200 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.63029 d | 56300 | 2.65 | 8.796 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 67.79341 d | 41610 | 2.22 | 8.595 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 87.47211 d | 37340 | 1.75 | 8.309 | 4 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 5, -3.4σ; another planet's transit or a gap's edge?)) |
| 89.35098 d | 44600 | 1.89 | 8.147 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 95.62779 d | 41930 | 1.89 | 8.001 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-676 b subtracted; 64,579 points over 1459.45 d, white noise 746.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.14186 d | 515.6 | 1.33 | 6.183 | 24 | candidate |
| 0.8365467 d | 218.4 | 0.159 | 5.861 | 0 |  (0 transits with data) |
| 0.6205251 d | 124.9 | 0.294 | 5.377 | 0 |  (0 transits with data) |
| 7.538531 d | 222.3 | 1.11 | 5.297 | 43 | candidate |
| 0.6790707 d | 139.4 | 0.246 | 5.267 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

