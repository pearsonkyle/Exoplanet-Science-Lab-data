# Kepler-1632

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271046694 | 10 | 30 min, 10 min, 2 min | 91,967 | 2458683 to 2460559 |
| Kepler | kplr008105398 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1632 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 6 | 10.9 | 0.01868 +0.00037 −0.00036 | 89.66 +0.04 −0.04 | 0.639 +0.044 −0.056 | 107.73 +5.69 −5.02 | 12.614 +0.180 −0.191 | 349 +14 −13 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 3.1 yr; T0 2455622.329430 ± 0.005180, P 224.15021186 ± 3.6e-3 d; χ²ᵣ 2.878, scatter 33.58 min (median error 10.9 min). No flag.

![O − C of Kepler-1632 b](figures/Kepler-1632_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1632 b folded, Kepler](figures/Kepler-1632_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1632 b subtracted; 91,555 points over 1875.84 d, white noise 3423 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.10915 d | 3431 | 1.46 | 6.295 | 4 | candidate |
| 87.33586 d | 3811 | 1.72 | 6.133 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 57.32679 d | 3128 | 1.32 | 5.934 | 4 | candidate |
| 74.86002 d | 2941 | 1.56 | 5.782 | 4 | alias (single event: one transit carries 52% of the SNR²) |
| 84.15893 d | 3586 | 1.86 | 5.702 | 2 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1632 b subtracted; 65,040 points over 1470.42 d, white noise 107.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.683213 d | 35.7 | 1.71 | 7.968 | 231 | threshold |
| 11.36655 d | 42.05 | 1.64 | 6.464 | 113 | alias |
| 73.04763 d | 55.22 | 5.13 | 6.24 | 19 | candidate |
| 9.301185 d | 33.37 | 1.72 | 5.87 | 138 | candidate |
| 51.35021 d | 52.09 | 3.88 | 5.851 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

