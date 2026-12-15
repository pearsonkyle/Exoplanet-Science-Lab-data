# Kepler-1729

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272708868 | 1 | 2 min | 18,409 | 2460507 to 2460533 |
| Kepler | kplr007135852 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1729 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 322 | 317 | 6.86 | 0.04213 +0.00057 −0.00046 | 89.24 +0.51 −0.86 | 0.147 +0.157 −0.098 | 11.04 +0.17 −0.37 | 3.013 +0.032 −0.031 | 1775 +49 −39 | ok, not converged, 317 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 317 times over 4.0 yr; T0 2455700.081734 ± 0.000264, P 4.22096605 ± 2.6e-6 d; χ²ᵣ 0.9576, scatter 7.561 min (median error 6.86 min). No flag.

No period stands out in the O − C.

Period change (not significant): -184.3 ± 447 ms/yr (ΔBIC 5.589).

![O − C of Kepler-1729 b](figures/Kepler-1729_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1729 b folded, Kepler](figures/Kepler-1729_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1729 b subtracted; 18,337 points over 26.5849 d, white noise 55530 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8501547 d | 23070 | 0.273 | 5.324 | 30 | alias |
| 6.056803 d | 20780 | 1.94 | 5.083 | 5 | candidate |
| 2.511806 d | 30750 | 0.391 | 4.907 | 10 | candidate |
| 0.5185465 d | 15070 | 0.336 | 4.875 | 48 | candidate |
| 1.555819 d | 24180 | 0.366 | 4.862 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1729 b subtracted; 64,578 points over 1459.45 d, white noise 485 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.448038 d | 97.62 | 0.601 | 5.945 | 0 |  (0 transits with data) |
| 0.9831389 d | 102.6 | 0.338 | 5.679 | 0 |  (0 transits with data) |
| 2.998528 d | 151.2 | 0.45 | 5.552 | 0 |  (0 transits with data) |
| 3.134648 d | 120.4 | 0.727 | 5.487 | 0 |  (0 transits with data) |
| 1.040446 d | 103.7 | 0.317 | 5.445 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

