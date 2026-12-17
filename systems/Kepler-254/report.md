# Kepler-254

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158665380 | 2 | 2 min | 30,214 | 2460480 to 2460559 |
| Kepler | kplr009334289 | 23 | 29 min, 59 s | 561,634 | 2454965 to 2456424 |

## Kepler-254 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | folded (SNR 64.3) | — | 0.03491 +0.00074 −0.00068 | 88.81 +0.68 −0.58 | 0.305 +0.128 −0.170 | 14.64 +0.57 −0.75 | 3.011 +0.048 −0.043 | 1219 +52 −47 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455693.55632 ± 0.00257, P 5.8266558 ± 0.0000355 d, 1290 ppm in the fold.

Kepler fit: 94 of 188 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-254 b folded, Kepler](figures/Kepler-254_b_kepler_fold.svg)

## Kepler-254 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 18.9) | — | 0.02215 +0.00096 −0.00086 | 89.16 +0.52 −0.41 | 0.360 +0.150 −0.220 | 24.20 +1.22 −1.25 | 3.719 +0.200 −0.181 | 491 +43 −37 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455695.44671 ± 0.00305, P 12.4122216 ± 0.0000898 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-254 c folded, Kepler](figures/Kepler-254_c_kepler_fold.svg)

## Kepler-254 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 19.9) | — | 0.02595 +0.00077 −0.00088 | 88.96 +0.19 −0.18 | 0.582 +0.062 −0.084 | 31.96 +1.81 −1.70 | 3.793 +0.107 −0.104 | 674 +41 −45 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455692.49978 ± 0.00317, P 18.7465065 ± 0.000141 d, 629 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-254 d folded, Kepler](figures/Kepler-254_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-254 b, Kepler-254 c, Kepler-254 d subtracted; 30,024 points over 79.3179 d, white noise 50560 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.97123 d | 21120 | 2.26 | 5.961 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 9.10097 d | 25860 | 0.9 | 5.666 | 5 | candidate |
| 10.98653 d | 15710 | 2.29 | 5.661 | 5 | alias (single event: one transit carries 54% of the SNR²) |
| 10.69475 d | 27240 | 0.961 | 5.456 | 4 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 7, -2.7σ; another planet's transit or a gap's edge?)) |
| 5.027777 d | 11680 | 2.35 | 5.435 | 8 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-254 b, Kepler-254 c, Kepler-254 d subtracted; 560,123 points over 1459.46 d, white noise 610.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.84892 d | 387.8 | 2.36 | 6.461 | 24 | alias |
| 17.80176 d | 169.3 | 4.56 | 6.369 | 62 | alias |
| 5.378628 d | 257.8 | 0.649 | 6.209 | 66 | unstable |
| 6.273043 d | 130.2 | 2.54 | 5.959 | 176 | alias |
| 5.826189 d | 105.1 | 3.42 | 5.945 | 190 | residue (one transit deviates (epoch 176, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

