# Kepler-555

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120572779 | 2 | 2 min | 34,488 | 2460480 to 2460533 |
| Kepler | kplr003833007 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-555 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | 81 | 10.2 | 0.02676 +0.00035 −0.00037 | 88.14 +0.23 −0.19 | 0.644 +0.038 −0.050 | 19.79 +1.01 −0.81 | 5.005 +0.052 −0.049 | 716 +19 −20 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 81 times over 3.9 yr; T0 2455694.187277 ± 0.000780, P 16.21773624 ± 3.1e-5 d; χ²ᵣ 1.097, scatter 12 min (median error 10.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6166 ± 5270 ms/yr (ΔBIC 2.893).

![O − C of Kepler-555 b](figures/Kepler-555_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-555 b folded, Kepler](figures/Kepler-555_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-555 b subtracted; 34,282 points over 53.2487 d, white noise 12300 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.83277 d | 12400 | 0.616 | 5.598 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.39599 d | 3998 | 0.533 | 5.506 | 21 | candidate |
| 4.006741 d | 6134 | 0.376 | 5.371 | 12 | candidate |
| 1.914451 d | 4813 | 0.266 | 5.339 | 27 | candidate |
| 14.01312 d | 9005 | 1.04 | 5.282 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-555 b subtracted; 64,554 points over 1459.45 d, white noise 229 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.35676 d | 160.6 | 4.24 | 7.272 | 16 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 11, 10.2σ; another planet's transit or a gap's edge?)) |
| 49.1513 d | 134.6 | 2.49 | 6.278 | 29 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 17, 8.2σ; another planet's transit or a gap's edge?)) |
| 6.353402 d | 90.97 | 0.669 | 5.976 | 0 |  (0 transits with data) |
| 11.49927 d | 89.59 | 1.24 | 5.865 | 58 | candidate |
| 2.187726 d | 48.02 | 0.661 | 5.292 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

