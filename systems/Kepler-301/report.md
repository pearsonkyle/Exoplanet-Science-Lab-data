# Kepler-301

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48419097 | 5 | 2 min | 78,309 | 2460313 to 2460559 |
| Kepler | kplr011389771 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-301 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 430 | folded (SNR 23.3) | — | 0.01280 +0.00044 −0.00044 | 87.76 +1.30 −0.90 | 0.329 +0.115 −0.188 | 8.33 +0.34 −0.31 | 2.184 +0.093 −0.055 | 164 +11 −11 | ok, 269 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 453 transits folded at one period: T0 2455695.49171 ± 0.00194, P 2.5085673 ± 0.0000115 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-301 b folded, Kepler](figures/Kepler-301_b_kepler_fold.svg)

## Kepler-301 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | folded (SNR 17.3) | — | 0.01379 +0.00066 −0.00072 | 87.43 +0.44 −0.35 | 0.627 +0.068 −0.097 | 13.95 +0.59 −0.55 | 2.366 +0.167 −0.142 | 190 +19 −19 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 212 transits folded at one period: T0 2455696.21949 ± 0.00198, P 5.4190646 ± 0.0000255 d, 185 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-301 c folded, Kepler](figures/Kepler-301_c_kepler_fold.svg)

## Kepler-301 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.74) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 22.7) | — | 0.01709 +0.00048 −0.00046 | 89.44 +0.33 −0.33 | 0.253 +0.138 −0.151 | 25.92 +0.87 −0.96 | 3.968 +0.115 −0.113 | 292 +17 −16 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 86 transits folded at one period: T0 2455692.67967 ± 0.00335, P 13.7513015 ± 0.000109 d, 292 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-301 d folded, Kepler](figures/Kepler-301_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-301 b, Kepler-301 c, Kepler-301 d subtracted; 77,831 points over 246.343 d, white noise 10160 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.84596 d | 2514 | 5.28 | 6.012 | 5 | alias |
| 25.43203 d | 2810 | 4.28 | 5.942 | 5 | candidate |
| 0.7914206 d | 1561 | 0.348 | 4.864 | 133 | candidate |
| 4.47597 d | 1014 | 4.37 | 4.845 | 25 | alias (one transit deviates (epoch 10, 3.4σ; another planet's transit or a gap's edge?)) |
| 20.14822 d | 2134 | 3.2 | 4.644 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-301 b, Kepler-301 c, Kepler-301 d subtracted; 51,346 points over 1459.45 d, white noise 258.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.48651 d | 219.5 | 3.22 | 6.693 | 15 | candidate |
| 59.37768 d | 194.9 | 3.25 | 6.447 | 17 | candidate |
| 3.846799 d | 47.94 | 2.76 | 5.848 | 275 | candidate (one transit deviates (epoch 25, -7.1σ; another planet's transit or a gap's edge?)) |
| 3.147392 d | 73.71 | 0.861 | 5.669 | 0 |  (0 transits with data) |
| 2.212556 d | 60.64 | 0.833 | 5.431 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

