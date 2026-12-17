# Kepler-359

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275568400 | 4 | 2 min | 73,397 | 2460313 to 2460559 |
| Kepler | kplr006696580 | 13 | 29 min, 59 s | 144,994 | 2455185 to 2456391 |

## Kepler-359 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 25.5) | — | 0.03336 +0.00379 −0.00332 | 88.44 +1.07 −1.10 | 0.780 +0.128 −0.412 | 28.77 +13.80 −9.05 | 4.625 +0.352 −0.242 | 1113 +267 −210 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455796.24533 ± 0.00372, P 25.5637192 ± 0.000273 d, 902 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-359 b folded, Kepler](figures/Kepler-359_b_kepler_fold.svg)

## Kepler-359 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | folded (SNR 25.8) | — | 0.04448 +0.00394 −0.00393 | 88.81 +0.43 −0.26 | 0.919 +0.028 −0.104 | 44.17 +17.34 −6.79 | 4.973 +0.331 −0.404 | 1979 +366 −334 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455780.57858 ± 0.00361, P 57.6894472 ± 0.000599 d, 1330 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-359 c folded, Kepler](figures/Kepler-359_c_kepler_fold.svg)

## Kepler-359 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.52) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 11.1) | — | 0.55887 +0.15495 −0.26053 | 88.15 +0.30 −0.40 | 1.532 +0.157 −0.266 | 46.42 +5.25 −7.11 | 3.742 +0.540 −0.424 | 312335 +197206 −223326 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 15 transits folded at one period: T0 2455806.61477 ± 0.00257, P 77.0871853 ± 0.000569 d, 783 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-359 d folded, Kepler](figures/Kepler-359_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-359 b, Kepler-359 c, Kepler-359 d subtracted; 73,056 points over 246.344 d, white noise 76320 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.96127 d | 43730 | 3.1 | 7.144 | 2 | unstable (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 14.31878 d | 19430 | 3.41 | 6.347 | 7 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 1, 5.6σ; another planet's transit or a gap's edge?)) |
| 10.17803 d | 31720 | 0.967 | 5.858 | 9 | alias |
| 22.28521 d | 21200 | 3.94 | 5.848 | 5 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (37569 and 11774 ppm): an eclipsing binary at 44.5704 d?) |
| 25.16148 d | 22160 | 3.35 | 5.666 | 5 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-359 b, Kepler-359 c, Kepler-359 d subtracted; 144,609 points over 1205.51 d, white noise 561.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.34535 d | 317.1 | 2.28 | 6.034 | 31 | alias |
| 14.6058 d | 272.1 | 1.28 | 5.543 | 42 | candidate |
| 0.6756727 d | 84.41 | 0.575 | 5.54 | 101 | alias |
| 22.97398 d | 177.1 | 3.98 | 5.428 | 47 | alias |
| 6.138565 d | 169.9 | 1.13 | 5.281 | 60 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

