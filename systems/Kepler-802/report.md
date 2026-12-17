# Kepler-802

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158114000 | 3 | 2 min | 46,133 | 2460480 to 2460559 |
| Kepler | kplr008806072 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-802 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 31 | 8.81 | 0.03126 +0.00057 −0.00047 | 89.83 +0.12 −0.13 | 0.176 +0.126 −0.124 | 57.76 +1.27 −1.70 | 5.361 +0.082 −0.073 | 977 +36 −29 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 31 times over 3.7 yr; T0 2455723.968726 ± 0.001090, P 40.05878539 ± 1.0e-4 d; χ²ᵣ 1.044, scatter 8.764 min (median error 8.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): -18040 ± 18400 ms/yr (ΔBIC 2.431).

![O − C of Kepler-802 b](figures/Kepler-802_b_oc.svg)

**Velocities:** no velocities.

![Kepler-802 b folded, Kepler](figures/Kepler-802_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-802 b subtracted; 45,878 points over 79.3177 d, white noise 16210 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.70841 d | 10380 | 3.22 | 7.429 | 2 | candidate (single event: one transit carries 87% of the SNR²) |
| 33.20086 d | 14230 | 3.17 | 7.407 | 1 |  (1 transit with data) |
| 37.9581 d | 14090 | 1.3 | 6.895 | 2 | unstable (single event: one transit carries 81% of the SNR²) |
| 31.7854 d | 9643 | 3.13 | 6.805 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 2, -2.5σ; another planet's transit or a gap's edge?)) |
| 27.13415 d | 9249 | 2.08 | 6.742 | 3 | alias (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-802 b subtracted; 64,561 points over 1459.45 d, white noise 281.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31388 d | 151.3 | 1.76 | 6.078 | 50 | candidate |
| 32.29354 d | 173.1 | 1.57 | 6.037 | 42 | candidate |
| 20.79547 d | 87.89 | 3.81 | 5.85 | 62 | candidate |
| 8.688082 d | 119 | 0.86 | 5.842 | 0 |  (0 transits with data) |
| 10.94598 d | 96.52 | 1.6 | 5.737 | 122 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

