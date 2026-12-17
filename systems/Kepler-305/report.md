# Kepler-305

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171879024 | 4 | 2 min | 74,113 | 2460313 to 2460559 |
| Kepler | kplr005219234 | 24 | 29 min, 59 s | 670,535 | 2455185 to 2456424 |

## Kepler-305 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 190 | folded (SNR 43.7) | — | 0.03251 +0.00095 −0.00086 | 88.83 +0.76 −0.70 | 0.308 +0.156 −0.195 | 15.11 +0.63 −0.90 | 2.723 +0.061 −0.059 | 1057 +63 −55 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455803.63362 ± 0.00235, P 5.4871032 ± 0.000036 d, 1070 ppm in the fold.

Kepler fit: 95 of 189 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-305 b folded, Kepler](figures/Kepler-305_b_kepler_fold.svg)

## Kepler-305 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 27.4) | — | 0.02769 +0.00103 −0.00096 | 89.15 +0.54 −0.57 | 0.297 +0.173 −0.188 | 19.95 +0.93 −1.06 | 3.094 +0.107 −0.112 | 767 +58 −52 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455806.15877 ± 0.00263, P 8.2908526 ± 0.0000611 d, 776 ppm in the fold.

Kepler fit: 63 of 126 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-305 c folded, Kepler](figures/Kepler-305_c_kepler_fold.svg)

## Kepler-305 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 17.2) | — | 0.03186 +0.00139 −0.00146 | 88.54 +0.14 −0.14 | 0.810 +0.029 −0.038 | 31.75 +1.93 −1.85 | 2.576 +0.109 −0.095 | 1015 +91 −91 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455811.74497 ± 0.00186, P 16.7385496 ± 0.0000871 d, 837 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-305 d folded, Kepler](figures/Kepler-305_d_kepler_fold.svg)

## Kepler-305 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 332 | folded (SNR 18.5) | — | 0.01919 +0.00101 −0.00104 | 88.46 +1.03 −1.03 | 0.285 +0.174 −0.188 | 10.55 +0.53 −0.54 | 2.251 +0.092 −0.100 | 368 +40 −39 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 348 transits folded at one period: T0 2455806.27216 ± 0.00186, P 3.2054143 ± 0.0000167 d, 384 ppm in the fold.

Kepler fit: 100 of 200 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-305 e folded, Kepler](figures/Kepler-305_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-305 b, Kepler-305 c, Kepler-305 d, Kepler-305 e subtracted; 73,788 points over 246.345 d, white noise 76270 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.64194 d | 52020 | 1.81 | 6.325 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.252285 d | 15550 | 0.432 | 6.308 | 81 | candidate |
| 8.582364 d | 27900 | 0.962 | 6.094 | 10 | unstable |
| 0.5987267 d | 5417 | 1.46 | 5.891 | 173 | candidate |
| 14.77989 d | 23360 | 2.31 | 5.768 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-305 b, Kepler-305 c, Kepler-305 d, Kepler-305 e subtracted; 668,842 points over 1238.55 d, white noise 2171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.88804 d | 707.6 | 2.42 | 6.866 | 12 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 8, 7.6σ; another planet's transit or a gap's edge?)) |
| 16.80188 d | 406.3 | 1.2 | 6.367 | 42 | residue |
| 6.655261 d | 226.2 | 1.5 | 6.264 | 150 | alias |
| 4.463018 d | 173.9 | 1.42 | 5.748 | 215 | alias |
| 3.745915 d | 168.2 | 1.24 | 5.659 | 196 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

