# Kepler-554

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27843707 | 5 | 2 min | 84,138 | 2460313 to 2460584 |
| Kepler | kplr012470954 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-554 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | folded (SNR 7.44) | — | 0.03794 +0.00360 −0.00341 | 87.34 +1.84 −2.03 | 0.292 +0.230 −0.201 | 6.37 +0.23 −0.23 | 2.256 +0.127 −0.202 | 1439 +286 −247 | ok, 62 windows |
| Kepler | 705 | 698 | 3.4 | 0.04406 +0.00072 −0.00065 | 86.36 +1.41 −0.86 | 0.402 +0.078 −0.139 | 6.33 +0.41 −0.20 | 2.213 +0.024 −0.015 | 1941 +64 −57 | ok, not converged, 698 windows |

TESS: too shallow to time transit by transit; all 70 transits folded at one period: T0 2460449.46520 ± 0.00329, P 1.9021882 ± 0.0000799 d, 1610 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 698 times over 4.0 yr; T0 2455688.244789 ± 0.000093, P 1.90220876 ± 4.3e-7 d; χ²ᵣ 1.072, scatter 3.761 min (median error 3.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): 0.9743 ± 72.1 ms/yr (ΔBIC 6.548).

![O − C of Kepler-554 b](figures/Kepler-554_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-554 b folded, TESS](figures/Kepler-554_b_tess_fold.svg)

![Kepler-554 b folded, Kepler](figures/Kepler-554_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-554 b subtracted; 83,706 points over 271.472 d, white noise 12260 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.503847 d | 2304 | 1.78 | 5.827 | 22 | candidate |
| 8.784054 d | 6356 | 0.368 | 5.821 | 14 | candidate |
| 8.976592 d | 4622 | 0.553 | 5.027 | 13 | candidate |
| 18.83102 d | 4158 | 1.14 | 5.013 | 8 | candidate |
| 0.6239437 d | 1184 | 0.539 | 4.752 | 185 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-554 b subtracted; 64,632 points over 1459.45 d, white noise 287.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.41153 d | 185.7 | 2.45 | 6.299 | 24 | candidate |
| 5.706494 d | 98.39 | 0.867 | 6.21 | 0 |  (0 transits with data) |
| 0.7459972 d | 72.58 | 0.192 | 5.963 | 0 |  (0 transits with data) |
| 1.97893 d | 67.71 | 0.496 | 5.489 | 0 |  (0 transits with data) |
| 0.520285 d | 52.93 | 0.206 | 5.413 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

