# Kepler-348

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169180792 | 7 | 30 min, 2 min | 94,357 | 2458683 to 2460559 |
| Kepler | kplr005384079 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-348 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 21.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 207 transits folded at one period: T0 2455685.32367 ± 0.00157, P 7.0567567 ± 0.0000262 d, 112 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-348 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.83) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 9.06) | — | 0.00777 +0.00041 −0.00044 | 88.73 +0.35 −0.27 | 0.499 +0.087 −0.125 | 22.52 +0.93 −0.81 | 5.118 +0.269 −0.246 | 60 +7 −7 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455693.49801 ± 0.00551, P 17.2654729 ± 0.000224 d, 53.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-348 c folded, Kepler](figures/Kepler-348_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-348 b, Kepler-348 c subtracted; 93,979 points over 1875.84 d, white noise 4412 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.7427 d | 10130 | 5.21 | 19.97 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 20.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.2σ; odd/even depths differ by 24.4σ (2561 and 30485 ppm): an eclipsing binary at 89.4854 d?) |
| 71.96149 d | 6511 | 5.22 | 15.91 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.8σ; odd/even depths differ by 26.9σ (1424 and 30452 ppm): an eclipsing binary at 143.9230 d?) |
| 89.95307 d | 6508 | 5.22 | 15.9 | 2 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.3σ; another planet's transit or a gap's edge?)) |
| 95.48475 d | 6005 | 5.24 | 15.45 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.1σ; odd/even depths differ by 27.1σ (1506 and 30430 ppm): an eclipsing binary at 190.9695 d?) |
| 67.4711 d | 6326 | 5.22 | 15.45 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ (997 and 6332 ppm): an eclipsing binary at 134.9422 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-348 b, Kepler-348 c subtracted; 65,045 points over 1470.42 d, white noise 89.04 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.292526 d | 13.27 | 7.37 | 10.11 | 1054 | threshold |
| 3.877093 d | 17.03 | 10.9 | 9.019 | 352 | threshold |
| 2.585076 d | 12.35 | 10.5 | 7.908 | 531 | alias |
| 1.938086 d | 10.16 | 10.4 | 7.438 | 702 | alias (odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (6 and 16 ppm): an eclipsing binary at 3.8762 d?) |
| 7.754797 d | 19.14 | 10.8 | 7.158 | 178 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

