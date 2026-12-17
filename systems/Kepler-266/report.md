# Kepler-266

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008240904 | 19 | 29 min, 59 s | 471,483 | 2455185 to 2456415 |

## Kepler-266 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 135 | folded (SNR 24.4) | — | 0.02143 +0.00050 −0.00057 | 88.26 +0.86 −0.63 | 0.393 +0.110 −0.186 | 12.89 +0.71 −0.74 | 3.700 +0.070 −0.065 | 459 +22 −24 | ok, 133 windows |

Kepler: too shallow to time transit by transit; all 151 transits folded at one period: T0 2455802.25764 ± 0.00323, P 6.6183491 ± 0.0000602 d, 440 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-266 b folded, Kepler](figures/Kepler-266_b_kepler_fold.svg)

## Kepler-266 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 9 | 12.8 | 0.03634 +0.00096 −0.00102 | 89.56 +0.08 −0.07 | 0.621 +0.060 −0.080 | 81.64 +5.59 −4.65 | 8.348 +0.158 −0.153 | 1321 +71 −73 | ok, 9 windows |

**All missions on one line:** 9 times over 2.9 yr; T0 2455941.247433 ± 0.003710, P 107.72423224 ± 1.3e-3 d; χ²ᵣ 2.115, scatter 20.51 min (median error 12.8 min). No flag.

Period change (not significant): -471400 ± 261000 ms/yr (ΔBIC -4.719).

![O − C of Kepler-266 c](figures/Kepler-266_c_oc.svg)

**Velocities:** no velocities.

![Kepler-266 c folded, Kepler](figures/Kepler-266_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-266 b, Kepler-266 c subtracted; 470,151 points over 1229.13 d, white noise 583.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.92662 d | 319.5 | 3.95 | 6.559 | 17 | alias (one transit deviates (epoch 11, 5.0σ; another planet's transit or a gap's edge?)) |
| 98.18786 d | 286.2 | 5.85 | 6.084 | 11 | alias (inconsistent depths: χ²/dof 10.4) |
| 3.796209 d | 154 | 0.842 | 5.315 | 83 | alias |
| 5.682064 d | 86.97 | 3.28 | 5.101 | 162 | candidate (one transit deviates (epoch 8, 6.1σ; another planet's transit or a gap's edge?)) |
| 2.621036 d | 79.67 | 1.9 | 5.026 | 346 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

