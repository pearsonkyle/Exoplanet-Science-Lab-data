# Kepler-327

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63366281 | 8 | 10 min, 2 min | 88,355 | 2459391 to 2460559 |
| Kepler | kplr008167996 | 27 | 29 min, 59 s | 680,354 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.95 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.166 mmag (an upper bound).

## Kepler-327 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| Kepler | 491 | folded (SNR 39.2) | — | 0.02079 +0.00050 −0.00046 | 88.67 +0.83 −0.70 | 0.259 +0.125 −0.159 | 11.07 +0.36 −0.38 | 1.730 +0.041 −0.035 | 432 +21 −19 | ok, 246 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 528 transits folded at one period: T0 2455694.78241 ± 0.00137, P 2.5495663 ± 0.00000832 d, 444 ppm in the fold.

Kepler fit: 246 of 491 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.009 +0.469 −0.391 g/cm³, every a/R★ from it): Rp/R★ 0.02250 +0.00105 −0.00112, i 88.05 +1.04 −0.70°, b 0.382 +0.125 −0.202, a/R★ 11.13 +0.42 −0.37.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 28720 m/s, mass < 160.3 M Jup (95%), e held.

![Kepler-327 b folded, Kepler](figures/Kepler-327_b_kepler_fold.svg)

## Kepler-327 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 25.6) | — | 0.01956 +0.00045 −0.00051 | 88.77 +0.46 −0.37 | 0.387 +0.095 −0.136 | 18.02 +0.76 −0.82 | 2.085 +0.042 −0.037 | 383 +18 −20 | ok, 234 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 259 transits folded at one period: T0 2455695.43284 ± 0.00185, P 5.2122991 ± 0.0000229 d, 363 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.009 +0.469 −0.391 g/cm³, every a/R★ from it): Rp/R★ 0.02093 +0.00102 −0.00096, i 89.11 +0.55 −0.52°, b 0.281 +0.154 −0.171, a/R★ 17.92 +0.67 −0.60.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 32940 m/s, mass < 248 M Jup (95%), e held.

![Kepler-327 c folded, Kepler](figures/Kepler-327_c_kepler_fold.svg)

## Kepler-327 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 34) | — | 0.03644 +0.00134 −0.00133 | 88.48 +0.08 −0.07 | 0.912 +0.009 −0.010 | 34.47 +1.49 −1.28 | 1.523 +0.043 −0.044 | 1328 +100 −95 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455691.58421 ± 0.00116, P 13.9694840 ± 0.0000385 d, 981 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.009 +0.469 −0.391 g/cm³, every a/R★ from it): Rp/R★ 0.03647 +0.00129 −0.00113, i 88.49 +0.07 −0.06°, b 0.911 +0.009 −0.010, a/R★ 34.58 +1.30 −1.16.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 39050 m/s, mass < 475.3 M Jup (95%), e held.

![Kepler-327 d folded, Kepler](figures/Kepler-327_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-327 b, Kepler-327 c, Kepler-327 d subtracted; 87,943 points over 1168.56 d, white noise 10950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.0072 d | 13180 | 2.61 | 7.036 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 82.1632 d | 14020 | 2.22 | 6.845 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 68.13017 d | 14150 | 2.03 | 6.532 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 83.14531 d | 15350 | 0.953 | 6.238 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 7.307695 d | 6051 | 0.428 | 5.417 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-327 b, Kepler-327 c, Kepler-327 d subtracted; 678,332 points over 1459.46 d, white noise 406.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.73719 d | 646.5 | 0.645 | 7.681 | 7 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 21, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ) |
| 96.90073 d | 289.3 | 3.54 | 7 | 15 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 15, 10.3σ; another planet's transit or a gap's edge?)) |
| 48.44624 d | 218.6 | 3.06 | 6.853 | 29 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 30, 10.1σ; another planet's transit or a gap's edge?)) |
| 2.340911 d | 101.9 | 0.545 | 5.772 | 190 | candidate |
| 0.8638728 d | 81.86 | 0.294 | 5.534 | 508 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-327 b, Kepler-327 c, Kepler-327 d subtracted; 766,634 points over 5594.69 d, white noise 1672 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.29764 d | 1027 | 0.462 | 8.945 | 5 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 15, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 3.8σ (1413 and 535 ppm): an eclipsing binary at 184.5953 d?) |
| 96.90051 d | 287.8 | 3.54 | 7.201 | 17 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 10.5σ; another planet's transit or a gap's edge?)) |
| 48.44639 d | 218.8 | 3.05 | 7.039 | 33 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 30, 11.1σ; another planet's transit or a gap's edge?)) |
| 51.9373 d | 194.3 | 3.97 | 6.64 | 28 | alias |
| 16.52869 d | 321 | 0.49 | 6.619 | 40 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 88, 10.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

