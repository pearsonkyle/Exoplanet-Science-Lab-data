# Kepler-297

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48304302 | 7 | 2 min | 110,208 | 2458683 to 2460559 |
| Kepler | kplr011122894 | 28 | 29 min, 59 s | 758,205 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 10.42 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.238 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.188 mmag (an upper bound).

## Kepler-297 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 31 | 9.12 | 0.02872 +0.00036 −0.00032 | 89.89 +0.08 −0.12 | 0.099 +0.101 −0.068 | 50.30 +0.64 −0.79 | 6.024 +0.067 −0.058 | 825 +21 −18 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 31 times over 3.9 yr; T0 2455665.078223 ± 0.004740, P 38.86852727 ± 4.3e-4 d; χ²ᵣ 16.97, scatter 36.03 min (median error 9.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1068.8 d, half-amplitude 48.5 ± 2.29 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.22e-13.

![O − C of Kepler-297 b](figures/Kepler-297_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.628 +0.050 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.02933 +0.00038 −0.00039, i 89.83 +0.10 −0.09°, b 0.152 +0.079 −0.083, a/R★ 50.66 +0.52 −0.66 (not converged: the uncertainties are approximate). Kepler-297 d: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 9353 m/s, mass < 162.9 M Jup (95%), e held.

![Kepler-297 b folded, Kepler](figures/Kepler-297_b_kepler_fold.svg)

## Kepler-297 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 1.92 | 0.06533 +0.00054 −0.00058 | 89.45 +0.03 −0.03 | 0.808 +0.015 −0.018 | 84.34 +2.87 −2.50 | 4.709 +0.044 −0.041 | 4268 +71 −76 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.7 yr; T0 2455782.209476 ± 0.006890, P 74.92888249 ± 1.2e-3 d; χ²ᵣ 368.4, scatter 35.4 min (median error 1.92 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1943.5 d, half-amplitude 75.26 ± 5.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000157 (near the sampling: an alias is possible).

![O − C of Kepler-297 c](figures/Kepler-297_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.628 +0.050 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.06645 +0.00034 −0.00036, i 89.39 +0.01 −0.01°, b 0.838 +0.006 −0.005, a/R★ 78.46 +0.81 −1.03 (not converged: the uncertainties are approximate). Kepler-297 d: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 19820 m/s, mass < 523.9 M Jup (95%), e held.

![Kepler-297 c folded, Kepler](figures/Kepler-297_c_kepler_fold.svg)

## Kepler-297 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 2.34 | 0.50381 +0.19272 −0.37503 | 89.35 +0.20 −0.08 | 1.427 +0.198 −0.411 | 126.19 +4.14 −2.94 | 4.390 +0.082 −0.093 | 253820 +231332 −237237 | ok, 9 windows |

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 9 times over 3.7 yr; T0 2455657.769902 ± 0.005570, P 150.02236779 ± 1.8e-3 d; χ²ᵣ 105.9, scatter 21.31 min (median error 2.34 min). Flags: excess scatter.

Period change (not significant): 415300 ± 331000 ms/yr (ΔBIC -164.8).

![O − C of Kepler-297 d](figures/Kepler-297_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.628 +0.050 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.72574 +0.05227 −0.08675, i 89.24 +0.04 −0.02°, b 1.661 +0.054 −0.089, a/R★ 124.64 +1.29 −1.63 (not converged: the uncertainties are approximate). Kepler-297 d: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 11240 m/s, mass < 342.7 M Jup (95%), e held.

![Kepler-297 d folded, Kepler](figures/Kepler-297_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-297 b, Kepler-297 c, Kepler-297 d subtracted; 109,575 points over 1875.85 d, white noise 10260 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.294739 d | 3603 | 0.418 | 6.206 | 32 | candidate |
| 1.42467 d | 1718 | 0.524 | 6.101 | 105 | candidate |
| 0.8517076 d | 1182 | 0.634 | 6.001 | 179 | candidate |
| 16.96639 d | 4291 | 1.19 | 5.578 | 6 | candidate |
| 2.769177 d | 1844 | 0.707 | 5.499 | 55 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-297 b, Kepler-297 c, Kepler-297 d subtracted; 755,991 points over 1459.46 d, white noise 263.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.822346 d | 69.78 | 0.443 | 6.401 | 272 | alias |
| 20.17339 d | 156.1 | 0.905 | 6.306 | 25 | candidate |
| 0.9111734 d | 47.39 | 0.452 | 6.219 | 543 | candidate |
| 0.5043248 d | 39.47 | 0.347 | 6.115 | 985 | alias (one transit deviates (epoch 2181, -9.0σ; another planet's transit or a gap's edge?)) |
| 29.8257 d | 129 | 1.76 | 5.992 | 41 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-297 b, Kepler-297 c, Kepler-297 d subtracted; 865,566 points over 5594.69 d, white noise 1184 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.90753 d | 163.9 | 4.24 | 7.005 | 17 | residue (one transit deviates (epoch 1, 4.3σ; another planet's transit or a gap's edge?)) |
| 27.69404 d | 85.72 | 3.74 | 6.068 | 49 | candidate |
| 29.82567 d | 127.9 | 1.76 | 5.963 | 47 | alias |
| 23.81778 d | 149 | 1.13 | 5.89 | 34 | alias |
| 19.3987 d | 132.8 | 1.14 | 5.884 | 43 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

