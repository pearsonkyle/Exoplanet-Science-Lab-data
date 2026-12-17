# Kepler-281

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008630788 | 18 | 29 min, 59 s | 231,618 | 2454965 to 2456424 |

## Kepler-281 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 81 | folded (SNR 20) | — | 0.01970 +0.00063 −0.00057 | 89.40 +0.42 −0.57 | 0.214 +0.182 −0.149 | 20.28 +0.61 −0.90 | 5.493 +0.098 −0.182 | 388 +25 −22 | ok, 81 windows |

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455687.17882 ± 0.00437, P 14.6464602 ± 0.000152 d, 407 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-281 b folded, Kepler](figures/Kepler-281_b_kepler_fold.svg)

## Kepler-281 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 35 | 35 | 6.59 | 0.04981 +0.00104 −0.00134 | 89.28 +0.30 −0.19 | 0.497 +0.094 −0.184 | 39.75 +3.60 −2.62 | 6.452 +0.073 −0.063 | 2481 +105 −131 | ok, 35 windows |

**All missions on one line:** 35 times over 3.9 yr; T0 2455683.809921 ± 0.001930, P 36.33758599 ± 1.6e-4 d; χ²ᵣ 6.383, scatter 15.9 min (median error 6.59 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 238.72 d, half-amplitude 16.35 ± 1.52 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000271.

![O − C of Kepler-281 c](figures/Kepler-281_c_oc.svg)

**Velocities:** no velocities.

![Kepler-281 c folded, Kepler](figures/Kepler-281_c_kepler_fold.svg)

## Kepler-281 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | folded (SNR 16.9) | — | 0.08750 +0.26020 −0.03145 | 89.36 +0.07 −0.20 | 1.020 +0.280 −0.045 | 92.61 +6.98 −5.10 | 4.622 +0.252 −0.238 | 7656 +113236 −4514 | ok, 8 windows |

Kepler: too shallow to time transit by transit; all 10 transits folded at one period: T0 2455712.36469 ± 0.00304, P 148.2714546 ± 0.00107 d, 1310 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-281 d folded, Kepler](figures/Kepler-281_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-281 b, Kepler-281 c, Kepler-281 d subtracted; 230,993 points over 1459.46 d, white noise 533.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.616191 d | 285.5 | 0.618 | 6.163 | 14 | alias |
| 6.272 d | 268.1 | 0.455 | 6.021 | 19 | candidate |
| 12.37375 d | 219.4 | 1.28 | 5.894 | 61 | alias |
| 10.25386 d | 219.7 | 0.981 | 5.67 | 12 | alias |
| 3.2054 d | 161.5 | 0.52 | 5.498 | 39 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

