# Kepler-347

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299158566 | 5 | 2 min | 80,177 | 2460313 to 2460559 |
| Kepler | kplr011450414 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-347 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 25.5) | — | 0.01504 +0.00040 −0.00033 | 88.80 +0.67 −0.50 | 0.325 +0.117 −0.175 | 15.47 +0.60 −0.70 | 6.076 +0.110 −0.131 | 226 +12 −10 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455696.15128 ± 0.00528, P 12.7984312 ± 0.00016 d, 215 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-347 b folded, Kepler](figures/Kepler-347_b_kepler_fold.svg)

## Kepler-347 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 12) | — | 0.01725 +0.00091 −0.00102 | 87.97 +0.12 −0.12 | 0.896 +0.014 −0.020 | 25.31 +1.24 −1.11 | 3.975 +0.243 −0.194 | 297 +32 −34 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455697.66180 ± 0.00276, P 27.3208551 ± 0.000179 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-347 c folded, Kepler](figures/Kepler-347_c_kepler_fold.svg)

## Kepler-347 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 8.04) | — | 0.01406 +0.00086 −0.00098 | 89.17 +0.08 −0.07 | 0.781 +0.035 −0.046 | 54.22 +2.68 −2.36 | 7.739 +0.579 −0.371 | 198 +25 −27 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455698.48368 ± 0.0099, P 85.5177000 ± 0.00201 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-347 d folded, Kepler](figures/Kepler-347_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-347 b, Kepler-347 c, Kepler-347 d subtracted; 79,706 points over 246.343 d, white noise 13380 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.78203 d | 3479 | 5.42 | 6.854 | 6 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 6.3σ; another planet's transit or a gap's edge?)) |
| 33.56968 d | 3308 | 6.05 | 6.593 | 5 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 6.5σ; another planet's transit or a gap's edge?)) |
| 1.897294 d | 2928 | 0.648 | 6.401 | 58 | candidate |
| 35.57321 d | 4040 | 6.7 | 6.23 | 4 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, 5.3σ; another planet's transit or a gap's edge?)) |
| 15.73535 d | 3668 | 3.14 | 6.222 | 7 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 10, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-347 b, Kepler-347 c, Kepler-347 d subtracted; 64,575 points over 1459.45 d, white noise 266.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.445383 d | 98.91 | 0.949 | 6.417 | 0 |  (0 transits with data) |
| 3.222686 d | 68.19 | 0.888 | 6.044 | 0 |  (0 transits with data) |
| 20.40379 d | 73.13 | 4.03 | 5.703 | 70 | alias |
| 0.5814922 d | 47.15 | 0.284 | 5.594 | 0 |  (0 transits with data) |
| 2.495457 d | 63.55 | 0.629 | 5.427 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

