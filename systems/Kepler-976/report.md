# Kepler-976

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009886255 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-976 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 13 | 8.96 | 0.04309 +0.00105 −0.00105 | 89.80 +0.09 −0.07 | 0.395 +0.112 −0.171 | 110.80 +6.06 −6.50 | 7.054 +0.119 −0.105 | 1857 +92 −90 | ok, 13 windows |

**All missions on one line:** 13 times over 3.5 yr; T0 2455650.791347 ± 0.001710, P 105.95673177 ± 5.0e-4 d; χ²ᵣ 0.9054, scatter 16.61 min (median error 8.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): -55950 ± 87500 ms/yr (ΔBIC 2.156).

![O − C of Kepler-976 b](figures/Kepler-976_b_oc.svg)

**Velocities:** no velocities.

![Kepler-976 b folded, Kepler](figures/Kepler-976_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-976 b subtracted; 64,587 points over 1459.45 d, white noise 484.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.98039 d | 290.5 | 1.6 | 6.49 | 47 | candidate |
| 16.09436 d | 232.1 | 1.29 | 6.247 | 56 | candidate |
| 93.94155 d | 315 | 3.59 | 6.205 | 16 | unstable |
| 68.84581 d | 347.8 | 2.34 | 6.124 | 19 | candidate |
| 12.74288 d | 232.9 | 1 | 5.998 | 5 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

