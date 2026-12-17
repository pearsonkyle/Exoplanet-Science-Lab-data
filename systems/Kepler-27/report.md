# Kepler-27

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137556626 | 4 | 2 min | 72,903 | 2460313 to 2460559 |
| Kepler | kplr005792202 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Kepler-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | 80 | 6.11 | 0.05156 +0.00160 −0.00144 | 89.02 +0.52 −0.41 | 0.514 +0.134 −0.245 | 29.79 +3.60 −3.26 | 3.610 +0.061 −0.062 | 2658 +167 −147 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 55 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 3.9 yr; T0 2455804.437678 ± 0.001100, P 15.33527756 ± 4.1e-5 d; χ²ᵣ 5.997, scatter 17.19 min (median error 6.11 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 711.38 d, half-amplitude 18.7 ± 1.03 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.26e-13.

![O − C of Kepler-27 b](figures/Kepler-27_b_oc.svg)

**Velocities:** no velocities.

![Kepler-27 b folded, Kepler](figures/Kepler-27_b_kepler_fold.svg)

## Kepler-27 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 4.41 | 0.06675 +0.00143 −0.00165 | 89.24 +0.20 −0.16 | 0.590 +0.074 −0.118 | 44.24 +3.64 −3.23 | 4.815 +0.067 −0.057 | 4456 +194 −217 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**All missions on one line:** 43 times over 3.9 yr; T0 2455769.692308 ± 0.001650, P 31.33063050 ± 1.2e-4 d; χ²ᵣ 11.48, scatter 15.39 min (median error 4.41 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 731.81 d, half-amplitude 17.82 ± 1.08 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000312.

![O − C of Kepler-27 c](figures/Kepler-27_c_oc.svg)

**Velocities:** no velocities.

![Kepler-27 c folded, Kepler](figures/Kepler-27_c_kepler_fold.svg)

## Kepler-27 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 195 | folded (SNR 24.1) | — | 0.02329 +0.00094 −0.00087 | 89.10 +0.60 −0.89 | 0.262 +0.219 −0.171 | 16.48 +1.07 −1.35 | 2.970 +0.124 −0.162 | 542 +45 −40 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 207 transits folded at one period: T0 2455693.49419 ± 0.00253, P 6.5462858 ± 0.0000393 d, 499 ppm in the fold.

Kepler fit: 65 of 195 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-27 d folded, Kepler](figures/Kepler-27_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-27 b, Kepler-27 c, Kepler-27 d subtracted; 72,525 points over 246.344 d, white noise 57650 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.714953 d | 7526 | 0.806 | 6.755 | 142 | candidate |
| 55.67036 d | 53010 | 1.1 | 6.687 | 2 | unstable (single event: one transit carries 68% of the SNR²) |
| 3.776308 d | 22390 | 0.409 | 6.479 | 29 | candidate |
| 3.050896 d | 8797 | 1.67 | 5.49 | 33 | alias |
| 3.572273 d | 15550 | 0.61 | 5.299 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-27 b, Kepler-27 c, Kepler-27 d subtracted; 1,286,748 points over 1459.46 d, white noise 2988 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.94847 d | 525.4 | 3.06 | 7.126 | 15 | residue |
| 58.89993 d | 294.6 | 5.79 | 7.097 | 22 | unstable (inconsistent depths: χ²/dof 5.3) |
| 45.77785 d | 292.7 | 4.13 | 6.578 | 29 | alias (inconsistent depths: χ²/dof 3.5) |
| 3.147325 d | 128.5 | 1.31 | 5.794 | 362 | alias |
| 4.727782 d | 213.1 | 0.692 | 5.705 | 185 | unstable (one transit deviates (epoch 203, 11.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

