# Kepler-299

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48304460 | 5 | 2 min | 79,485 | 2460313 to 2460559 |
| Kepler | kplr011014932 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-299 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 456 | folded (SNR 14) | — | 0.01157 +0.00041 −0.00038 | 88.85 +0.78 −1.06 | 0.164 +0.148 −0.110 | 8.21 +0.29 −0.24 | 2.703 +0.078 −0.105 | 134 +10 −9 | ok, 429 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 492 transits folded at one period: T0 2455695.70284 ± 0.00232, P 2.9272212 ± 0.0000161 d, 122 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-299 b folded, Kepler](figures/Kepler-299_b_kepler_fold.svg)

## Kepler-299 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 198 | folded (SNR 28) | — | 0.01770 +0.00048 −0.00040 | 89.22 +0.52 −0.61 | 0.205 +0.145 −0.136 | 14.74 +0.48 −0.48 | 3.527 +0.107 −0.103 | 313 +17 −14 | ok, 196 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 209 transits folded at one period: T0 2455694.43124 ± 0.00298, P 6.8859297 ± 0.0000487 d, 330 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-299 c folded, Kepler](figures/Kepler-299_c_kepler_fold.svg)

## Kepler-299 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.76) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 12.4) | — | 0.01419 +0.00060 −0.00055 | 89.54 +0.31 −0.38 | 0.200 +0.154 −0.137 | 24.70 +0.92 −0.91 | 4.582 +0.180 −0.188 | 201 +17 −15 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455700.21665 ± 0.00388, P 15.0548114 ± 0.000139 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-299 d folded, Kepler](figures/Kepler-299_d_kepler_fold.svg)

## Kepler-299 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 10.5) | — | 0.01527 +0.00094 −0.00094 | 89.48 +0.25 −0.18 | 0.432 +0.132 −0.200 | 47.02 +2.17 −2.08 | 5.667 +0.413 −0.327 | 233 +29 −28 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455703.72935 ± 0.00544, P 38.2872722 ± 0.000494 d, 239 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-299 e folded, Kepler](figures/Kepler-299_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-299 b, Kepler-299 c, Kepler-299 d, Kepler-299 e subtracted; 79,012 points over 246.343 d, white noise 20290 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.79233 d | 6784 | 4.51 | 6.128 | 3 | alias (single event: one transit carries 55% of the SNR²) |
| 1.164451 d | 4075 | 0.457 | 5.968 | 95 | alias |
| 18.25393 d | 7169 | 1.91 | 5.496 | 6 | candidate (single event: one transit carries 51% of the SNR²) |
| 3.978222 d | 3076 | 2.15 | 5.195 | 27 | alias |
| 0.6453252 d | 3274 | 0.282 | 5.085 | 171 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-299 b, Kepler-299 c, Kepler-299 d, Kepler-299 e subtracted; 64,565 points over 1459.45 d, white noise 387.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.111499 d | 89.93 | 0.601 | 5.721 | 0 |  (0 transits with data) |
| 5.853544 d | 131.2 | 0.777 | 5.648 | 0 |  (0 transits with data) |
| 1.529728 d | 76.69 | 0.543 | 5.443 | 0 |  (0 transits with data) |
| 1.656238 d | 67.19 | 0.605 | 4.803 | 0 |  (0 transits with data) |
| 2.07748 d | 78.39 | 0.502 | 4.612 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

