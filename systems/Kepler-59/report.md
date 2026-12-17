# Kepler-59

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158393923 | 4 | 2 min | 63,798 | 2460313 to 2460559 |
| Kepler | kplr009821454 | 25 | 29 min, 59 s | 577,861 | 2454965 to 2456424 |

## Kepler-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 9.59) | — | 0.00853 +0.00057 −0.00061 | 87.77 +0.48 −0.42 | 0.635 +0.082 −0.120 | 16.26 +0.95 −0.86 | 4.368 +0.371 −0.335 | 73 +10 −10 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455694.74888 ± 0.00486, P 11.8692484 ± 0.000137 d, 69.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-59 b folded, Kepler](figures/Kepler-59_b_kepler_fold.svg)

## Kepler-59 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 17.6) | — | 0.01396 +0.00058 −0.00046 | 88.03 +0.20 −0.23 | 0.738 +0.046 −0.048 | 21.39 +1.21 −1.22 | 4.483 +0.150 −0.204 | 195 +16 −13 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455699.84138 ± 0.00301, P 17.9776564 ± 0.000128 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-59 c folded, Kepler](figures/Kepler-59_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-59 b, Kepler-59 c subtracted; 63,412 points over 246.343 d, white noise 11740 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.4657 d | 6385 | 1.49 | 7.382 | 6 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 26.74806 d | 4946 | 3.97 | 6.924 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 6, 3.7σ; another planet's transit or a gap's edge?)) |
| 23.5596 d | 5108 | 2.97 | 6.878 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?)) |
| 14.67446 d | 11170 | 1.11 | 6.867 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 39.64097 d | 7529 | 1.97 | 6.482 | 3 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-59 b, Kepler-59 c subtracted; 576,077 points over 1459.46 d, white noise 209.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.66018 d | 149.9 | 1.19 | 6.699 | 24 | alias |
| 68.71031 d | 149.2 | 2.5 | 6.638 | 19 | alias |
| 32.81542 d | 85.55 | 2.93 | 5.806 | 39 | alias (one transit deviates (epoch 34, 5.9σ; another planet's transit or a gap's edge?)) |
| 4.019412 d | 71.3 | 0.525 | 5.745 | 89 | candidate |
| 7.165143 d | 66.75 | 0.999 | 5.493 | 58 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

