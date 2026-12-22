# Kepler-805

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275573748 | 9 | 30 min, 10 min, 2 min | 85,588 | 2458683 to 2460559 |
| Kepler | kplr008822366 | 27 | 29 min, 59 s | 684,712 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 3.286 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 27.97 mmag (an upper bound).

## Kepler-805 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 50.3) | — | 0.01366 +0.00021 −0.00020 | 89.52 +0.30 −0.28 | 0.238 +0.124 −0.147 | 28.18 +0.68 −1.06 | 8.240 +0.066 −0.068 | 187 +6 −5 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455674.88738 ± 0.00713, P 30.8638541 ± 0.000518 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 2986 m/s, mass < 54.02 M Jup (95%), e held.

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

**TESS + Kepler:** Kepler-805 b subtracted; 767,831 points over 5605.67 d, white noise 249.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.2197 d | 35.78 | 5.04 | 6.59 | 44 | alias (inconsistent depths: χ²/dof 2.5) |
| 49.6308 d | 46.1 | 2.94 | 5.134 | 29 | candidate |
| 91.90445 d | 55.12 | 3.47 | 5.036 | 16 | alias |
| 21.04404 d | 32.95 | 2.22 | 4.917 | 72 | alias |
| 21.28687 d | 22.06 | 4.1 | 4.592 | 71 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

