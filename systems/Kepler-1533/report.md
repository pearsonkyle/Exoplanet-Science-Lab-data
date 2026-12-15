# Kepler-1533

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008636434 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1533 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 6.87 | 0.02227 +0.00045 −0.00033 | 89.89 +0.08 −0.12 | 0.252 +0.212 −0.177 | 126.17 +3.70 −10.67 | 18.523 +0.149 −0.131 | 496 +20 −14 | ok, 5 windows |

**All missions on one line:** 5 times over 3.4 yr; T0 2455746.161383 ± 0.002300, P 308.54511431 ± 1.5e-3 d; χ²ᵣ 0.4293, scatter 4.81 min (median error 6.87 min). No flag.

![O − C of Kepler-1533 b](figures/Kepler-1533_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1533 b folded, Kepler](figures/Kepler-1533_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1533 b subtracted; 65,052 points over 1470.42 d, white noise 112.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.61122 d | 57.18 | 3.7 | 6.062 | 26 | candidate |
| 74.33367 d | 76.01 | 3.12 | 5.82 | 17 | candidate |
| 37.16736 d | 54.84 | 2.53 | 5.754 | 37 | candidate |
| 40.65925 d | 49.49 | 3.42 | 5.677 | 34 | candidate |
| 7.4768 d | 14.91 | 6.29 | 5.548 | 183 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

