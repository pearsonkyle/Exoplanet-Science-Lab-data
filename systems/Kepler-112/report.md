# Kepler-112

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272943597 | 9 | 30 min, 10 min, 2 min | 88,046 | 2458683 to 2460559 |
| Kepler | kplr007626506 | 34 | 29 min, 59 s | 1,166,975 | 2454965 to 2456424 |

## Kepler-112 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 4.38) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | 150 | 4.62 | 0.02597 +0.00033 −0.00023 | 89.41 +0.39 −0.64 | 0.189 +0.185 −0.125 | 18.45 +0.31 −1.01 | 3.513 +0.017 −0.015 | 674 +17 −12 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.38; 7.1 and above the same search at other phases are needed).

Kepler fit: 75 of 150 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 150 times over 4.0 yr; T0 2455614.489996 ± 0.000220, P 8.40887243 ± 5.3e-6 d; χ²ᵣ 1.04, scatter 4.581 min (median error 4.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): 306.3 ± 906 ms/yr (ΔBIC 4.892).

![O − C of Kepler-112 b](figures/Kepler-112_b_oc.svg)

![Kepler-112 b folded, Kepler](figures/Kepler-112_b_kepler_fold.svg)

## Kepler-112 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 4.84 | 0.02672 +0.00095 −0.00050 | 89.45 +0.33 −0.39 | 0.396 +0.199 −0.223 | 41.18 +2.98 −5.02 | 5.026 +0.042 −0.037 | 714 +51 −26 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**All missions on one line:** 43 times over 3.9 yr; T0 2455634.039597 ± 0.000506, P 28.57423759 ± 4.2e-5 d; χ²ᵣ 1.188, scatter 5.491 min (median error 4.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5738 ± 6940 ms/yr (ΔBIC 2.949).

![O − C of Kepler-112 c](figures/Kepler-112_c_oc.svg)

![Kepler-112 c folded, Kepler](figures/Kepler-112_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-112 b, Kepler-112 c subtracted; 87,680 points over 1875.84 d, white noise 7701 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.50816 d | 12130 | 2.06 | 7.619 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 97.86539 d | 16430 | 2.25 | 7.385 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 71.76956 d | 7856 | 2.06 | 7.165 | 4 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 15, 3.5σ; another planet's transit or a gap's edge?)) |
| 99.00986 d | 11420 | 2.45 | 6.869 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 64.06603 d | 11200 | 1.9 | 6.794 | 3 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-112 b, Kepler-112 c subtracted; 1,164,097 points over 1459.45 d, white noise 778.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.15148 d | 55.61 | 0.716 | 6.292 | 156 | candidate |
| 1.500556 d | 31.6 | 0.585 | 5.943 | 525 | alias |
| 1.99441 d | 25.56 | 1.13 | 5.811 | 461 | alias |
| 4.044887 d | 40.46 | 0.925 | 5.765 | 194 | candidate |
| 2.157719 d | 35.13 | 0.632 | 5.736 | 362 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

