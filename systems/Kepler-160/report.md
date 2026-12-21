# Kepler-160

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158555483 | 4 | 2 min | 66,695 | 2460313 to 2460533 |
| Kepler | kplr007269974 | 29 | 29 min, 59 s | 810,954 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 15.47 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-160 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 292 | folded (SNR 31.8) | — | 0.01516 +0.00038 −0.00039 | 88.43 +0.93 −0.63 | 0.294 +0.101 −0.171 | 10.67 +0.35 −0.41 | 3.003 +0.043 −0.036 | 230 +12 −12 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 314 transits folded at one period: T0 2455695.31993 ± 0.00269, P 4.3094022 ± 0.0000276 d, 222 ppm in the fold.

Kepler fit: 145 of 289 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.242 +0.178 −0.171 g/cm³, every a/R★ from it): Rp/R★ 0.01586 +0.00096 −0.00100, i 87.30 +1.24 −0.70°, b 0.509 +0.114 −0.232, a/R★ 10.68 +0.49 −0.51.

**Velocities:** no useful velocities.

![Kepler-160 b folded, Kepler](figures/Kepler-160_b_kepler_fold.svg)

## Kepler-160 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | 88 | 6.34 | 0.03305 +0.00045 −0.00051 | 88.92 +0.28 −0.24 | 0.427 +0.074 −0.098 | 22.57 +0.96 −0.93 | 4.364 +0.038 −0.035 | 1092 +30 −33 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 37 windows (the model integrates over the longer exposure).

**All missions on one line:** 88 times over 3.9 yr; T0 2455744.250449 ± 0.001030, P 13.69945268 ± 3.4e-5 d; χ²ᵣ 5.003, scatter 14.2 min (median error 6.34 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 888.06 d, half-amplitude 19.04 ± 1.09 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.18e-20.

![O − C of Kepler-160 c](figures/Kepler-160_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.242 +0.178 −0.171 g/cm³, every a/R★ from it): Rp/R★ 0.03303 +0.00053 −0.00053, i 89.03 +0.37 −0.29°, b 0.391 +0.096 −0.138, a/R★ 23.10 +1.05 −1.11.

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

**TESS + Kepler:** Kepler-160 b, Kepler-160 c subtracted; 875,448 points over 5568.63 d, white noise 1295 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.995 d | 171.6 | 1.9 | 5.456 | 25 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 19, 7.5σ; another planet's transit or a gap's edge?)) |
| 53.86703 d | 98.19 | 5.55 | 5.381 | 24 | alias |
| 47.14531 d | 86.91 | 5.76 | 5.195 | 30 | alias |
| 33.23297 d | 138.4 | 1.77 | 5.161 | 38 | alias |
| 46.52916 d | 124 | 2.55 | 5.002 | 30 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 22, 7.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

