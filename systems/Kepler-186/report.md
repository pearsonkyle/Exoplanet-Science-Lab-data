# Kepler-186

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268159861 | 7 | 2 min | 128,679 | 2459420 to 2460559 |
| Kepler | kplr008120608 | 32 | 29 min, 59 s | 1,026,194 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 11.04 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 11 seasons, rms beyond its errors 4.923 mmag (an upper bound).

## Kepler-186 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 306 | folded (SNR 31.1) | — | 0.02004 +0.00058 −0.00058 | 88.42 +0.65 −0.52 | 0.410 +0.110 −0.157 | 14.94 +0.77 −0.86 | 1.856 +0.048 −0.039 | 401 +23 −23 | ok, 153 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 322 transits folded at one period: T0 2455693.16096 ± 0.00153, P 3.8867890 ± 0.0000141 d, 396 ppm in the fold.

Kepler fit: 153 of 305 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.327 +0.711 −0.649 g/cm³, every a/R★ from it): Rp/R★ 0.01845 +0.00162 −0.00161, i 88.92 +0.75 −0.89°, b 0.287 +0.220 −0.201, a/R★ 15.12 +0.79 −0.80.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 9989 m/s, mass < 51.9 M Jup (95%), e held.

![Kepler-186 b folded, Kepler](figures/Kepler-186_b_kepler_fold.svg)

## Kepler-186 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 36) | — | 0.02395 +0.00053 −0.00054 | 88.97 +0.45 −0.33 | 0.407 +0.101 −0.167 | 22.66 +1.28 −1.23 | 2.301 +0.044 −0.039 | 574 +26 −26 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455697.70711 ± 0.00202, P 7.2673223 ± 0.0000348 d, 545 ppm in the fold.

Kepler fit: 77 of 154 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.327 +0.711 −0.649 g/cm³, every a/R★ from it): Rp/R★ 0.02291 +0.00162 −0.00163, i 88.61 +0.42 −0.34°, b 0.555 +0.114 −0.160, a/R★ 22.95 +1.19 −1.21.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 12020 m/s, mass < 78 M Jup (95%), e held.

![Kepler-186 c folded, Kepler](figures/Kepler-186_c_kepler_fold.svg)

## Kepler-186 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 32.8) | — | 0.02549 +0.00051 −0.00054 | 89.17 +0.23 −0.20 | 0.488 +0.083 −0.113 | 33.73 +2.06 −1.84 | 2.726 +0.035 −0.037 | 650 +26 −27 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455690.39709 ± 0.00238, P 13.3429776 ± 0.0000753 d, 615 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 51 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.327 +0.711 −0.649 g/cm³, every a/R★ from it): Rp/R★ 0.02657 +0.00134 −0.00125, i 88.97 +0.20 −0.19°, b 0.615 +0.094 −0.101, a/R★ 34.40 +1.79 −1.81.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 11630 m/s, mass < 95.22 M Jup (95%), e held.

![Kepler-186 d folded, Kepler](figures/Kepler-186_d_kepler_fold.svg)

## Kepler-186 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 23) | — | 0.02321 +0.00055 −0.00057 | 89.44 +0.17 −0.15 | 0.468 +0.090 −0.122 | 47.99 +2.72 −2.76 | 3.248 +0.045 −0.044 | 539 +26 −26 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455703.84650 ± 0.00288, P 22.4077578 ± 0.000153 d, 494 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 31 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.327 +0.711 −0.649 g/cm³, every a/R★ from it): Rp/R★ 0.02263 +0.00096 −0.00097, i 89.50 +0.19 −0.16°, b 0.423 +0.108 −0.153, a/R★ 48.61 +2.53 −2.56.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 12670 m/s, mass < 126 M Jup (95%), e held.

![Kepler-186 e folded, Kepler](figures/Kepler-186_e_kepler_fold.svg)

## Kepler-186 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | folded (SNR 8.34) | — | 0.01827 +0.00111 −0.00125 | 89.76 +0.04 −0.04 | 0.644 +0.072 −0.092 | 152.89 +9.22 −7.81 | 5.121 +0.297 −0.278 | 334 +42 −44 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 11 transits folded at one period: T0 2455659.54857 ± 0.00684, P 129.9448601 ± 0.00211 d, 296 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.327 +0.711 −0.649 g/cm³, every a/R★ from it): Rp/R★ 0.01820 +0.00115 −0.00111, i 89.78 +0.04 −0.04°, b 0.608 +0.076 −0.089, a/R★ 156.90 +8.17 −8.27.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 10280 m/s, mass < 198.7 M Jup (95%), e held.

![Kepler-186 f folded, Kepler](figures/Kepler-186_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-186 b, Kepler-186 c, Kepler-186 d, Kepler-186 e, Kepler-186 f subtracted; 128,197 points over 1139.21 d, white noise 12500 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.94848 d | 7798 | 1.25 | 5.788 | 3 | candidate |
| 2.281962 d | 3581 | 0.218 | 5.773 | 77 | candidate |
| 1.14101 d | 1352 | 0.676 | 5.476 | 158 | candidate |
| 4.803641 d | 2965 | 0.593 | 5.463 | 38 | alias |
| 11.89552 d | 3947 | 0.876 | 5.402 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-186 b, Kepler-186 c, Kepler-186 d, Kepler-186 e, Kepler-186 f subtracted; 1,023,334 points over 1459.46 d, white noise 1448 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.06931 d | 182.6 | 1.57 | 7.371 | 82 | unstable (one transit deviates (epoch 79, 6.3σ; another planet's transit or a gap's edge?)) |
| 38.93699 d | 197.2 | 3.18 | 7.199 | 33 | candidate (inconsistent depths: χ²/dof 3.0) |
| 24.17483 d | 209.6 | 1.87 | 6.888 | 49 | unstable (one transit deviates (epoch 40, 6.9σ; another planet's transit or a gap's edge?)) |
| 3.539963 d | 79.87 | 1.43 | 6.164 | 312 | candidate (inconsistent depths: χ²/dof 1.8) |
| 1.010552 d | 47.84 | 0.937 | 5.766 | 678 | alias (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-186 b, Kepler-186 c, Kepler-186 d, Kepler-186 e, Kepler-186 f subtracted; 1,152,007 points over 5594.7 d, white noise 1483 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.11739 d | 442.4 | 1.82 | 8.086 | 14 | alias (inconsistent depths: χ²/dof 9.4) |
| 14.06933 d | 185.3 | 1.56 | 7.964 | 96 | unstable (one transit deviates (epoch 79, 6.6σ; another planet's transit or a gap's edge?)) |
| 38.93684 d | 199 | 3.18 | 7.766 | 37 | candidate (inconsistent depths: χ²/dof 3.1) |
| 82.59275 d | 375.6 | 1.97 | 7.701 | 17 | threshold (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 11, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (533 and 239 ppm): an eclipsing binary at 165.1855 d?) |
| 68.95377 d | 333 | 2.25 | 7.687 | 19 | alias (inconsistent depths: χ²/dof 5.7) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

