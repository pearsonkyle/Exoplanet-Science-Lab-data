# Kepler-319

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121786630 | 9 | 30 min, 10 min, 2 min | 86,626 | 2458683 to 2460533 |
| Kepler | kplr004644952 | 27 | 29 min, 59 s | 680,351 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 11.52 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 12.91 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 283 | folded (SNR 33.7) | — | 0.01692 +0.00042 −0.00045 | 87.74 +0.36 −0.33 | 0.520 +0.057 −0.069 | 13.17 +0.48 −0.46 | 2.212 +0.057 −0.055 | 286 +14 −15 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455692.44536 ± 0.00183, P 4.3627311 ± 0.000019 d, 274 ppm in the fold.

Kepler fit: 141 of 282 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.256 +0.255 −0.200 g/cm³, every a/R★ from it): Rp/R★ 0.01670 +0.00087 −0.00090, i 87.99 +0.74 −0.48°, b 0.461 +0.098 −0.165, a/R★ 13.14 +0.48 −0.40.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 6225 m/s, mass < 50.01 M Jup (95%), e held.

![Kepler-319 b folded, Kepler](figures/Kepler-319_b_kepler_fold.svg)

## Kepler-319 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 178 | folded (SNR 62.7) | — | 0.02993 +0.00046 −0.00043 | 87.34 +0.14 −0.12 | 0.824 +0.014 −0.016 | 17.79 +0.62 −0.54 | 1.842 +0.027 −0.025 | 896 +28 −25 | ok, 177 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455692.44487 ± 0.00143, P 6.9413537 ± 0.0000236 d, 746 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.256 +0.255 −0.200 g/cm³, every a/R★ from it): Rp/R★ 0.03015 +0.00073 −0.00068, i 87.42 +0.15 −0.14°, b 0.805 +0.019 −0.022, a/R★ 17.91 +0.65 −0.55.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 9818 m/s, mass < 94.04 M Jup (95%), e held.

![Kepler-319 c folded, Kepler](figures/Kepler-319_c_kepler_fold.svg)

## Kepler-319 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 21.5) | — | 0.02201 +0.00050 −0.00052 | 89.24 +0.07 −0.06 | 0.652 +0.034 −0.040 | 49.38 +1.82 −1.58 | 3.866 +0.077 −0.075 | 484 +22 −23 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455698.85210 ± 0.00301, P 31.7822080 ± 0.000227 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.256 +0.255 −0.200 g/cm³, every a/R★ from it): Rp/R★ 0.02197 +0.00081 −0.00077, i 89.24 +0.08 −0.07°, b 0.653 +0.042 −0.048, a/R★ 49.39 +1.79 −1.51.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 9286 m/s, mass < 150.7 M Jup (95%), e held.

![Kepler-319 d folded, Kepler](figures/Kepler-319_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-319 b, Kepler-319 c, Kepler-319 d subtracted; 86,155 points over 1849.77 d, white noise 5940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.01824 d | 3891 | 3.49 | 7.57 | 5 | alias |
| 73.93072 d | 6680 | 1.76 | 7.449 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 54.49716 d | 6057 | 2.1 | 7.394 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 94.94842 d | 6791 | 1.94 | 7.29 | 3 | candidate |
| 77.85263 d | 6271 | 2.29 | 6.995 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-319 b, Kepler-319 c, Kepler-319 d subtracted; 678,199 points over 1459.46 d, white noise 172.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8160691 d | 35.81 | 6.98 | 13.97 | 1539 | threshold (inconsistent depths: χ²/dof 4.0) |
| 37.20305 d | 222.9 | 6.17 | 12.4 | 35 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 31.1; odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (304 and 155 ppm): an eclipsing binary at 74.4061 d?) |
| 13.04655 d | 104.2 | 10.9 | 12.3 | 95 | threshold (inconsistent depths: χ²/dof 7.1; secondary eclipse at phase 0.376, 81% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 1.860381 d | 35.5 | 11.2 | 11.39 | 683 | threshold (inconsistent depths: χ²/dof 5.1) |
| 0.7678046 d | 27.64 | 7.43 | 11.35 | 1642 | threshold (inconsistent depths: χ²/dof 3.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-319 b, Kepler-319 c, Kepler-319 d subtracted; 764,713 points over 5568.63 d, white noise 812.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.13059 d | 345.8 | 5.45 | 13.62 | 19 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 50.0; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (249 and 410 ppm): an eclipsing binary at 156.2612 d?) |
| 46.50638 d | 194.9 | 10.3 | 13.55 | 34 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 42.7; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (144 and 249 ppm): an eclipsing binary at 93.0128 d?) |
| 37.20239 d | 222.7 | 6.08 | 13.53 | 43 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 30.1; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (301 and 155 ppm): an eclipsing binary at 74.4048 d?) |
| 13.0462 d | 125.7 | 6.72 | 13.29 | 112 | threshold (inconsistent depths: χ²/dof 6.9; secondary eclipse at phase 0.375, 75% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 99.52508 d | 382.6 | 4.88 | 13.16 | 16 | threshold (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 59.1; odd/even depths differ by 3.1σ; odd/even transits offset by -96.7 min (3.9σ): an eccentric eclipsing binary at 199.0502 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

