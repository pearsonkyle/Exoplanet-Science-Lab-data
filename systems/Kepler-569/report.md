# Kepler-569

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48353203 | 4 | 2 min | 63,181 | 2460313 to 2460559 |
| Kepler | kplr011015323 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-569 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 37 | 7.45 | 0.02998 +0.00048 −0.00046 | 89.55 +0.17 −0.12 | 0.367 +0.086 −0.130 | 47.04 +2.02 −1.81 | 5.340 +0.060 −0.056 | 899 +29 −28 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.7 yr; T0 2455744.355588 ± 0.000966, P 34.18884492 ± 7.6e-5 d; χ²ᵣ 1.464, scatter 9.258 min (median error 7.45 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7461 ± 13500 ms/yr (ΔBIC 3.165).

![O − C of Kepler-569 b](figures/Kepler-569_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-569 b folded, Kepler](figures/Kepler-569_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-569 b subtracted; 62,803 points over 246.343 d, white noise 10440 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.1078 d | 2709 | 4.14 | 6.48 | 7 | candidate |
| 3.037993 d | 2228 | 1.25 | 5.86 | 29 | candidate |
| 30.21116 d | 4290 | 2.1 | 5.647 | 4 | alias |
| 14.69103 d | 5202 | 1.14 | 5.553 | 5 | candidate |
| 14.2336 d | 3632 | 1.51 | 5.481 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-569 b subtracted; 64,555 points over 1459.45 d, white noise 215.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.94329 d | 108.4 | 0.847 | 5.997 | 0 |  (0 transits with data) |
| 4.697859 d | 67.46 | 0.783 | 5.823 | 0 |  (0 transits with data) |
| 43.44777 d | 123.9 | 2.19 | 5.723 | 29 | candidate |
| 0.9774142 d | 39.87 | 0.43 | 5.591 | 0 |  (0 transits with data) |
| 5.540174 d | 67.03 | 0.81 | 5.472 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

