# Kepler-416

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137217372 | 3 | 2 min | 55,301 | 2460340 to 2460559 |
| Kepler | kplr004157325 | 24 | 29 min, 59 s | 670,539 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 41.17 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 3.841 mmag (an upper bound).

## Kepler-416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 48.9) | — | 0.02157 +0.00050 −0.00044 | 89.05 +0.63 −0.60 | 0.247 +0.139 −0.161 | 14.83 +0.46 −0.65 | 3.219 +0.061 −0.056 | 465 +22 −19 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 180 transits folded at one period: T0 2455805.71403 ± 0.00278, P 6.3194328 ± 0.0000491 d, 478 ppm in the fold.

Kepler fit: 84 of 167 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.381 +0.125 −0.122 g/cm³, every a/R★ from it): Rp/R★ 0.02183 +0.00081 −0.00075, i 88.63 +0.66 −0.47°, b 0.340 +0.112 −0.162, a/R★ 14.29 +0.42 −0.43.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 21100 m/s, mass < 211.3 M Jup (95%), e held.

![Kepler-416 b folded, Kepler](figures/Kepler-416_b_kepler_fold.svg)

## Kepler-416 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 35.6) | — | 0.02115 +0.00040 −0.00043 | 89.54 +0.30 −0.36 | 0.184 +0.134 −0.119 | 22.66 +0.53 −0.75 | 4.115 +0.064 −0.060 | 447 +17 −18 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455803.79652 ± 0.00366, P 12.2094576 ± 0.000125 d, 437 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.381 +0.125 −0.122 g/cm³, every a/R★ from it): Rp/R★ 0.02118 +0.00077 −0.00080, i 89.61 +0.28 −0.35°, b 0.151 +0.130 −0.108, a/R★ 22.16 +0.65 −0.67.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 17750 m/s, mass < 227.3 M Jup (95%), e held.

![Kepler-416 c folded, Kepler](figures/Kepler-416_c_kepler_fold.svg)

## Kepler-416 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 345 | folded (SNR 25.7) | — | 0.01377 +0.00049 −0.00046 | 89.04 +0.68 −0.92 | 0.148 +0.133 −0.103 | 8.75 +0.31 −0.29 | 2.676 +0.087 −0.087 | 190 +14 −12 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 367 transits folded at one period: T0 2455805.13113 ± 0.00223, P 3.0764393 ± 0.0000191 d, 193 ppm in the fold.

Kepler fit: 115 of 343 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.381 +0.125 −0.122 g/cm³, every a/R★ from it): Rp/R★ 0.01445 +0.00124 −0.00124, i 87.89 +1.33 −1.37°, b 0.326 +0.204 −0.207, a/R★ 8.84 +0.26 −0.27.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 33060 m/s, mass < 270.7 M Jup (95%), e held.

![Kepler-416 d folded, Kepler](figures/Kepler-416_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-416 b, Kepler-416 c, Kepler-416 d subtracted; 55,052 points over 219.427 d, white noise 27800 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 3.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.812968 d | 4236 | 5.93 | 5.852 | 28 | candidate |
| 8.437539 d | 7603 | 5.76 | 5.83 | 9 | candidate |
| 6.213293 d | 6893 | 4.68 | 5.469 | 13 | residue |
| 20.28268 d | 22010 | 1.45 | 5.325 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 11.26236 d | 9377 | 3 | 4.772 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-416 b, Kepler-416 c, Kepler-416 d subtracted; 668,515 points over 1238.55 d, white noise 662.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.84301 d | 177.5 | 3.8 | 9.848 | 42 | threshold |
| 97.2961 d | 320 | 3.26 | 8.632 | 11 | threshold (inconsistent depths: χ²/dof 18.0) |
| 50.80379 d | 107.9 | 8.77 | 7.337 | 22 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 7.9; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (45 and 167 ppm): an eclipsing binary at 101.6076 d?) |
| 33.86926 d | 86.73 | 9.16 | 7.08 | 31 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 6.7) |
| 12.42084 d | 79.96 | 4.12 | 6.496 | 84 | residue (inconsistent depths: χ²/dof 1.8; odd/even depths differ by 6.6σ; odd/even depths differ by 6.1σ (161 and 9 ppm): an eclipsing binary at 24.8417 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-416 b, Kepler-416 c, Kepler-416 d subtracted; 723,767 points over 5373.79 d, white noise 1074 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.84295 d | 177.3 | 3.8 | 9.672 | 45 | threshold |
| 97.29484 d | 313.2 | 3.53 | 8.623 | 12 | alias (inconsistent depths: χ²/dof 16.3) |
| 67.70298 d | 151.3 | 7.33 | 7.832 | 17 | candidate |
| 38.56907 d | 97.97 | 7.17 | 6.717 | 33 | candidate |
| 34.94106 d | 100.9 | 5.42 | 5.69 | 32 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

