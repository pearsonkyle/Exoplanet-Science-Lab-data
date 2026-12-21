# Kepler-1130

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164882482 | 11 | 30 min, 2 min, 10 min | 140,450 | 2458683 to 2460559 |
| Kepler | kplr009006186 | 28 | 29 min, 59 s | 680,827 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.946 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.523 mmag (an upper bound).

## Kepler-1130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 230 | folded (SNR 21.1) | — | 0.00917 +0.00025 −0.00025 | 87.13 +0.21 −0.22 | 0.701 +0.030 −0.035 | 13.94 +0.49 −0.46 | 2.167 +0.069 −0.052 | 84 +5 −5 | ok, 228 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455686.94750 ± 0.00181, P 5.4529758 ± 0.0000233 d, 78 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.740 +0.171 −0.150 g/cm³, every a/R★ from it): Rp/R★ 0.01024 +0.00070 −0.00073, i 86.88 +0.29 −0.22°, b 0.764 +0.040 −0.060, a/R★ 13.98 +0.44 −0.41.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 1144 m/s, mass < 9.379 M Jup (95%), e held.

![Kepler-1130 b folded, Kepler](figures/Kepler-1130_b_kepler_fold.svg)

## Kepler-1130 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 19.2) | — | 0.00713 +0.00035 −0.00035 | 87.05 +0.80 −0.57 | 0.511 +0.091 −0.134 | 9.92 +0.33 −0.32 | 2.192 +0.136 −0.139 | 51 +5 −5 | ok, 191 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 415 transits folded at one period: T0 2455687.74306 ± 0.00174, P 3.2666210 ± 0.0000134 d, 52.7 ppm in the fold.

Kepler fit: 191 of 381 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.740 +0.171 −0.150 g/cm³, every a/R★ from it): Rp/R★ 0.00802 +0.00165 −0.00111, i 86.06 +1.69 −1.14°, b 0.683 +0.200 −0.294, a/R★ 9.94 +0.32 −0.29.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1192 m/s, mass < 8.296 M Jup (95%), e held.

![Kepler-1130 c folded, Kepler](figures/Kepler-1130_c_kepler_fold.svg)

## Kepler-1130 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 295 | folded (SNR 11.5) | — | 0.00602 +0.00043 −0.00041 | 88.82 +0.85 −1.31 | 0.242 +0.267 −0.174 | 11.72 +0.41 −0.35 | 2.698 +0.132 −0.311 | 36 +5 −5 | ok, 147 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 317 transits folded at one period: T0 2455688.22755 ± 0.00199, P 4.2722572 ± 0.00002 d, 36.6 ppm in the fold.

Kepler fit: 147 of 294 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.740 +0.171 −0.150 g/cm³, every a/R★ from it): Rp/R★ 0.00748 +0.00074 −0.00080, i 88.17 +1.18 −1.06°, b 0.379 +0.219 −0.243, a/R★ 11.88 +0.38 −0.35.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 1803 m/s, mass < 13.59 M Jup (95%), e held.

![Kepler-1130 d folded, Kepler](figures/Kepler-1130_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1130 b, Kepler-1130 c, Kepler-1130 d subtracted; 139,872 points over 1875.84 d, white noise 3019 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.77601 d | 4803 | 2.56 | 10.23 | 2 | alias (single event: one transit carries 51% of the SNR²; odd/even depths differ by 6.7σ (4322 and 16958 ppm): an eclipsing binary at 157.5520 d?; odd/even transits offset by -54.4 min (12.6σ): an eccentric eclipsing binary at 157.5520 d?) |
| 66.43358 d | 6571 | 1.98 | 10.05 | 2 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 24, 9.6σ; another planet's transit or a gap's edge?)) |
| 95.53389 d | 4288 | 1.2 | 7.908 | 2 | candidate (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.5σ (7018 and 2907 ppm): an eclipsing binary at 191.0678 d?) |
| 89.93101 d | 4217 | 1.42 | 7.647 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 98.05173 d | 3259 | 1.29 | 7.251 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 16, 3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1130 b, Kepler-1130 c, Kepler-1130 d subtracted; 677,880 points over 1470.43 d, white noise 79.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.14513 d | 78.55 | 6.99 | 11.1 | 17 | threshold (inconsistent depths: χ²/dof 18.4) |
| 30.11853 d | 45.03 | 7.29 | 10.43 | 44 | threshold (inconsistent depths: χ²/dof 8.4; odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (61 and 32 ppm): an eclipsing binary at 60.2371 d?) |
| 42.45268 d | 49.43 | 8.86 | 10.43 | 29 | threshold (inconsistent depths: χ²/dof 15.9; secondary eclipse at phase 0.225, 69% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 65.31377 d | 84.64 | 5.03 | 10.37 | 21 | threshold (inconsistent depths: χ²/dof 11.4; odd/even depths differ by 3.3σ) |
| 17.80307 d | 34.19 | 6.76 | 9.679 | 73 | threshold (inconsistent depths: χ²/dof 5.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1130 b, Kepler-1130 c, Kepler-1130 d subtracted; 817,753 points over 5605.67 d, white noise 380.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.15572 d | 63.94 | 9.19 | 12.28 | 21 | alias (inconsistent depths: χ²/dof 25.3) |
| 30.1189 d | 44.46 | 7.46 | 12.06 | 53 | threshold (inconsistent depths: χ²/dof 10.3; odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (60 and 31 ppm): an eclipsing binary at 60.2378 d?) |
| 42.45102 d | 50.65 | 8.33 | 11.82 | 36 | candidate (inconsistent depths: χ²/dof 15.9; secondary eclipse at phase 0.225, 65% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 40.27301 d | 102.5 | 2.23 | 11.72 | 38 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 15.1) |
| 27.31222 d | 59.68 | 3.61 | 10.46 | 54 | threshold (inconsistent depths: χ²/dof 7.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

