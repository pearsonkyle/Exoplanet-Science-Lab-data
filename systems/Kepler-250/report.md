# Kepler-250

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159098652 | 1 | 2 min | 16,730 | 2460507 to 2460533 |
| Kepler | kplr008226994 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-250 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 330 | folded (SNR 9.87) | — | 0.01195 +0.00059 −0.00064 | 89.12 +0.58 −0.71 | 0.201 +0.153 −0.133 | 12.87 +0.52 −0.51 | 2.418 +0.112 −0.112 | 143 +14 −15 | ok, 297 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 348 transits folded at one period: T0 2455692.30816 ± 0.00241, P 4.1480910 ± 0.0000237 d, 132 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-250 b folded, Kepler](figures/Kepler-250_b_kepler_fold.svg)

## Kepler-250 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 41.4) | — | 0.02644 +0.00066 −0.00073 | 88.50 +0.33 −0.27 | 0.498 +0.067 −0.095 | 18.86 +0.91 −0.78 | 2.600 +0.065 −0.045 | 699 +35 −38 | ok, 167 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455694.18791 ± 0.00217, P 7.1568108 ± 0.0000369 d, 711 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-250 c folded, Kepler](figures/Kepler-250_c_kepler_fold.svg)

## Kepler-250 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 21.6) | — | 0.02447 +0.02859 −0.00584 | 88.82 +0.80 −0.49 | 0.702 +0.290 −0.474 | 34.18 +1.52 −1.40 | 2.889 +1.001 −1.462 | 599 +2217 −252 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 83 transits folded at one period: T0 2455690.12675 ± 0.00176, P 17.6483480 ± 0.0000738 d, 646 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-250 d folded, Kepler](figures/Kepler-250_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-250 b, Kepler-250 c, Kepler-250 d subtracted; 16,635 points over 26.5819 d, white noise 27470 ppm; periods 0.5 to 13.291 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5931503 d | 8364 | 0.335 | 5.373 | 40 | candidate |
| 1.3889 d | 7062 | 0.954 | 4.738 | 16 | alias |
| 3.81856 d | 13950 | 0.591 | 4.63 | 6 | candidate |
| 1.186331 d | 8132 | 0.534 | 4.628 | 20 | alias |
| 3.191029 d | 12920 | 0.683 | 4.61 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-250 b, Kepler-250 c, Kepler-250 d subtracted; 64,614 points over 1459.45 d, white noise 455.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.289359 d | 188.9 | 0.668 | 6.084 | 0 |  (0 transits with data) |
| 3.89668 d | 115 | 0.792 | 5.204 | 0 |  (0 transits with data) |
| 7.729137 d | 108 | 1.69 | 5.066 | 171 | unstable |
| 0.6029354 d | 56.06 | 0.449 | 4.82 | 0 |  (0 transits with data) |
| 0.5438648 d | 87.77 | 0.157 | 4.639 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

