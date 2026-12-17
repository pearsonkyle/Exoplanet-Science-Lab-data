# Kepler-805

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275573748 | 9 | 30 min, 10 min, 2 min | 85,588 | 2458683 to 2460559 |
| Kepler | kplr008822366 | 27 | 29 min, 59 s | 684,712 | 2454954 to 2456424 |

## Kepler-805 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 49) | — | 0.01359 +0.00021 −0.00021 | 89.50 +0.32 −0.28 | 0.245 +0.123 −0.150 | 28.02 +0.70 −1.14 | 8.277 +0.071 −0.066 | 185 +6 −6 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455674.88738 ± 0.00713, P 30.8638541 ± 0.000518 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-805 b folded, Kepler](figures/Kepler-805_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-805 b subtracted; 85,161 points over 1875.84 d, white noise 2343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.5. Listed: 0.5492233 d (671 ppm, SNR 15.73, 417 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.86741 d | 195600 | 0.431 | 114.7 | 1 | residue (1 transit with data) |
| 53.9219 d | 195800 | 0.431 | 114.5 | 0 | residue (0 transits with data) |
| 94.3633 d | 195800 | 0.431 | 114.4 | 0 | residue (0 transits with data) |
| 75.50484 d | 81170 | 0.603 | 73.72 | 1 | residue (1 transit with data) |
| 89.83701 d | 76880 | 0.431 | 72.51 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-805 b subtracted; 682,399 points over 1470.42 d, white noise 89.52 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.22001 d | 35.68 | 4.97 | 6.545 | 37 | alias (inconsistent depths: χ²/dof 2.8) |
| 28.65766 d | 20.22 | 10.2 | 6.185 | 47 | unstable (inconsistent depths: χ²/dof 3.8) |
| 22.05661 d | 18.76 | 8.63 | 5.926 | 59 | alias |
| 8.634751 d | 14.44 | 5.8 | 5.777 | 148 | alias (one transit deviates (epoch 147, -5.3σ; another planet's transit or a gap's edge?)) |
| 0.8467392 d | 5.043 | 4.79 | 5.773 | 1526 | alias (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

