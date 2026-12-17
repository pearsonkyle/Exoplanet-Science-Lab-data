# Kepler-406

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63066101 | 9 | 30 min, 10 min, 2 min | 84,644 | 2458683 to 2460559 |
| Kepler | kplr008753657 | 40 | 29 min, 59 s | 1,414,678 | 2454954 to 2456424 |

## Kepler-406 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| Kepler | 522 | folded (SNR 78.3) | — | 0.01247 +0.00025 −0.00025 | 89.02 +0.68 −0.98 | 0.121 +0.117 −0.085 | 7.07 +0.12 −0.13 | 2.631 +0.036 −0.030 | 156 +6 −6 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 554 transits folded at one period: T0 2455687.67314 ± 0.00234, P 2.4263040 ± 0.0000134 d, 157 ppm in the fold.

Kepler fit: 86 of 515 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-406 b folded, Kepler](figures/Kepler-406_b_kepler_fold.svg)

## Kepler-406 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 269 | folded (SNR 21.6) | — | 0.00656 +0.00046 −0.00045 | 87.44 +1.00 −0.58 | 0.504 +0.096 −0.193 | 11.22 +0.45 −0.42 | 2.737 +0.224 −0.158 | 43 +6 −6 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 294 transits folded at one period: T0 2455686.61454 ± 0.0027, P 4.6233418 ± 0.0000294 d, 50.7 ppm in the fold.

Kepler fit: 67 of 268 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-406 c folded, Kepler](figures/Kepler-406_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-406 b, Kepler-406 c subtracted; 84,209 points over 1875.84 d, white noise 1892 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 22.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.77675 d | 448800 | 0.29 | 221 | 0 | residue (0 transits with data) |
| 63.83215 d | 450600 | 0.29 | 221 | 0 | residue (0 transits with data) |
| 98.23323 d | 446800 | 0.29 | 201.9 | 0 | threshold (0 transits with data) |
| 99.38504 d | 446700 | 0.29 | 201.9 | 0 | threshold (0 transits with data) |
| 68.76298 d | 445900 | 0.29 | 201.9 | 0 | threshold (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-406 b, Kepler-406 c subtracted; 1,410,046 points over 1470.43 d, white noise 426.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.35153 d | 170.6 | 1.31 | 9.386 | 11 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 14, 21.3σ; another planet's transit or a gap's edge?)) |
| 6.388448 d | 50.69 | 0.569 | 7.729 | 151 | candidate |
| 78.5392 d | 62.74 | 3.99 | 7.585 | 16 | residue (one transit deviates (epoch 7, 5.3σ; another planet's transit or a gap's edge?)) |
| 42.81576 d | 65.44 | 2.17 | 7.449 | 30 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 34, 20.4σ; another planet's transit or a gap's edge?)) |
| 83.49678 d | 44.98 | 7.67 | 7.302 | 15 | residue (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 6, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

