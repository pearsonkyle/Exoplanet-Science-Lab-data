# Kepler-256

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009466668 | 18 | 29 min, 59 s | 198,619 | 2454965 to 2456424 |

## Kepler-256 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 732 | folded (SNR 19.5) | — | 0.01178 +0.00046 −0.00043 | 87.81 +1.44 −1.47 | 0.234 +0.147 −0.154 | 6.06 +0.23 −0.22 | 1.997 +0.076 −0.068 | 139 +11 −10 | ok, 419 windows |

Kepler: too shallow to time transit by transit; all 790 transits folded at one period: T0 2455694.27422 ± 0.00168, P 1.6204711 ± 0.00000646 d, 143 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-256 b folded, Kepler](figures/Kepler-256_b_kepler_fold.svg)

## Kepler-256 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 351 | folded (SNR 25.1) | — | 0.01442 +0.00032 −0.00035 | 89.23 +0.51 −0.78 | 0.128 +0.125 −0.085 | 9.59 +0.22 −0.24 | 2.709 +0.048 −0.057 | 208 +9 −10 | ok, 335 windows |

Kepler: too shallow to time transit by transit; all 380 transits folded at one period: T0 2455694.68822 ± 0.0024, P 3.3880103 ± 0.0000193 d, 225 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-256 c folded, Kepler](figures/Kepler-256_c_kepler_fold.svg)

## Kepler-256 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 208 | folded (SNR 21.9) | — | 0.01506 +0.00039 −0.00043 | 89.38 +0.42 −0.62 | 0.150 +0.146 −0.101 | 13.99 +0.40 −0.44 | 3.177 +0.093 −0.086 | 227 +12 −13 | ok, 204 windows |

Kepler: too shallow to time transit by transit; all 223 transits folded at one period: T0 2455694.97739 ± 0.00279, P 5.8390899 ± 0.0000386 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-256 d folded, Kepler](figures/Kepler-256_d_kepler_fold.svg)

## Kepler-256 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 111 | folded (SNR 19.1) | — | 0.01603 +0.00059 −0.00053 | 89.05 +0.53 −0.36 | 0.358 +0.119 −0.188 | 21.65 +1.02 −0.98 | 3.567 +0.107 −0.086 | 257 +19 −17 | ok, 110 windows |

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455690.90664 ± 0.00307, P 10.6817156 ± 0.000078 d, 265 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-256 e folded, Kepler](figures/Kepler-256_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-256 b, Kepler-256 c, Kepler-256 d, Kepler-256 e subtracted; 198,014 points over 1459.45 d, white noise 339 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.92857 d | 376.4 | 2.87 | 6.599 | 9 | candidate (single event: one transit carries 55% of the SNR²) |
| 30.97503 d | 108 | 6.84 | 6.248 | 35 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 16, 10.0σ; another planet's transit or a gap's edge?)) |
| 7.920269 d | 70.98 | 2.87 | 5.408 | 150 | alias (one transit deviates (epoch 183, 7.5σ; another planet's transit or a gap's edge?)) |
| 0.9284427 d | 65.67 | 0.343 | 5.192 | 106 | alias |
| 0.5159041 d | 36.35 | 0.482 | 4.575 | 194 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

