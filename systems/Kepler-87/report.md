# Kepler-87

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010028792 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-87 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 11 | 2.67 | 0.06589 +0.00067 −0.00070 | 89.52 +0.05 −0.05 | 0.583 +0.037 −0.047 | 67.47 +2.45 −2.31 | 11.956 +0.082 −0.071 | 4342 +89 −92 | ok, 11 windows |

**All missions on one line:** 11 times over 3.8 yr; T0 2455686.571398 ± 0.002140, P 114.73635407 ± 5.8e-4 d; χ²ᵣ 13.87, scatter 9.276 min (median error 2.67 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -91990 ± 101000 ms/yr (ΔBIC -9.004).

![O − C of Kepler-87 b](figures/Kepler-87_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-87 b folded, Kepler](figures/Kepler-87_b_kepler_fold.svg)

## Kepler-87 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 4 | 14 | 0.02658 +0.00046 −0.00052 | 89.95 +0.04 −0.06 | 0.081 +0.087 −0.058 | 84.74 +2.28 −2.04 | 18.052 +0.451 −0.447 | 706 +25 −28 | ok, 4 windows |

**All missions on one line:** 4 times over 2.6 yr; T0 2455501.698284 ± 0.086900, P 191.24261547 ± 4.5e-2 d; χ²ᵣ 342.5, scatter 180.4 min (median error 14 min). No flag.

![O − C of Kepler-87 c](figures/Kepler-87_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-87 c folded, Kepler](figures/Kepler-87_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-87 b, Kepler-87 c subtracted; 51,535 points over 1459.45 d, white noise 268.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.833924 d | 57.65 | 4.93 | 8.063 | 187 | threshold |
| 8.977194 d | 66.98 | 4.44 | 7.014 | 118 | candidate |
| 11.66743 d | 83.59 | 3.08 | 6.56 | 95 | alias |
| 64.17711 d | 239.9 | 1.86 | 6.348 | 18 | alias |
| 17.50127 d | 78.14 | 4.71 | 6.112 | 61 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

