# Kepler-161

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159444082 | 5 | 2 min | 87,305 | 2460313 to 2460559 |
| Kepler | kplr007440748 | 18 | 29 min, 59 s | 168,596 | 2454965 to 2456424 |

## Kepler-161 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 249 | folded (SNR 71) | — | 0.02682 +0.00089 −0.00088 | 87.29 +0.21 −0.21 | 0.705 +0.033 −0.038 | 14.90 +0.47 −0.51 | 1.890 +0.060 −0.063 | 719 +49 −46 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 268 transits folded at one period: T0 2455696.28933 ± 0.00171, P 4.9213559 ± 0.0000199 d, 619 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-161 b folded, Kepler](figures/Kepler-161_b_kepler_fold.svg)

## Kepler-161 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 45.9) | — | 0.02798 +0.00215 −0.00177 | 87.35 +0.15 −0.15 | 0.873 +0.026 −0.030 | 18.88 +0.63 −0.65 | 1.559 +0.113 −0.111 | 783 +125 −96 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455695.99871 ± 0.00114, P 7.0642966 ± 0.0000192 d, 590 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-161 c folded, Kepler](figures/Kepler-161_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-161 b, Kepler-161 c subtracted; 86,808 points over 246.343 d, white noise 11340 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.15565 d | 5454 | 0.991 | 6.45 | 9 | candidate |
| 27.32717 d | 13540 | 0.405 | 5.676 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 12.0σ; another planet's transit or a gap's edge?)) |
| 1.599316 d | 2540 | 0.373 | 5.315 | 75 | candidate |
| 14.65241 d | 5232 | 1.03 | 4.783 | 6 | candidate |
| 21.57327 d | 4806 | 1.17 | 4.751 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-161 b, Kepler-161 c subtracted; 167,960 points over 1459.46 d, white noise 207.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.1634 d | 210.2 | 2.34 | 7.812 | 21 | alias (inconsistent depths: χ²/dof 4.9) |
| 9.273787 d | 82.9 | 2.16 | 7.565 | 132 | alias (inconsistent depths: χ²/dof 1.6) |
| 3.631956 d | 39.11 | 3.44 | 6.972 | 342 | alias (inconsistent depths: χ²/dof 1.7) |
| 5.663348 d | 47.15 | 3.67 | 6.898 | 219 | alias (inconsistent depths: χ²/dof 1.7) |
| 4.630916 d | 50.06 | 2.22 | 6.518 | 261 | unstable (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

