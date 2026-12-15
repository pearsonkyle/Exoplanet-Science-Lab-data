# Kepler-160

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158555483 | 4 | 2 min | 66,695 | 2460313 to 2460533 |
| Kepler | kplr007269974 | 29 | 29 min, 59 s | 810,954 | 2454965 to 2456424 |

## Kepler-160 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.92) | — | — | — | — | — | — | — | not run |
| Kepler | 292 | folded (SNR 31.8) | — | 0.01510 +0.00041 −0.00042 | 88.60 +0.81 −0.74 | 0.260 +0.123 −0.149 | 10.62 +0.32 −0.41 | 3.031 +0.049 −0.044 | 228 +12 −12 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 313 transits folded at one period: T0 2455695.31993 ± 0.00269, P 4.3094022 ± 0.0000276 d, 222 ppm in the fold.

Kepler fit: 143 of 286 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-160 b folded, Kepler](figures/Kepler-160_b_kepler_fold.svg)

## Kepler-160 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | 88 | 6.34 | 0.03305 +0.00045 −0.00051 | 88.92 +0.28 −0.24 | 0.427 +0.074 −0.098 | 22.57 +0.96 −0.93 | 4.364 +0.038 −0.035 | 1092 +30 −33 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 37 windows (the model integrates over the longer exposure).

**All missions on one line:** 88 times over 3.9 yr; T0 2455744.250449 ± 0.001030, P 13.69945268 ± 3.4e-5 d; χ²ᵣ 5.003, scatter 14.2 min (median error 6.34 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 888.06 d, half-amplitude 19.04 ± 1.09 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.18e-20.

![O − C of Kepler-160 c](figures/Kepler-160_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-160 c folded, Kepler](figures/Kepler-160_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-160 b, Kepler-160 c subtracted; 66,303 points over 220.275 d, white noise 15870 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.46111 d | 10600 | 0.97 | 6.311 | 4 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 53.82231 d | 6163 | 5.41 | 6.111 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 23.0117 d | 9304 | 1.01 | 6.074 | 5 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 21.43081 d | 3908 | 3.06 | 4.788 | 5 | candidate (single event: one transit carries 54% of the SNR²) |
| 2.112228 d | 2127 | 1.29 | 4.71 | 44 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-160 b, Kepler-160 c subtracted; 808,723 points over 1459.46 d, white noise 301.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.542026 d | 69.93 | 2.06 | 6.676 | 191 | candidate |
| 1.001306 d | 39.73 | 0.655 | 5.413 | 531 | alias |
| 1.410015 d | 41.2 | 0.827 | 5.28 | 378 | alias |
| 0.9840664 d | 38.9 | 0.627 | 5.263 | 541 | alias |
| 1.940349 d | 37.74 | 1.27 | 5.192 | 489 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

