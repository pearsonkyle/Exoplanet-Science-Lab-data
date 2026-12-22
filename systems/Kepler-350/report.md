# Kepler-350

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120498491 | 7 | 30 min, 10 min, 2 min | 50,333 | 2458683 to 2460533 |
| Kepler | kplr004636578 | 27 | 29 min, 59 s | 680,360 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 8.513 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-350 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.11) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 11.3) | — | 0.00897 +0.00080 −0.00077 | 88.77 +0.82 −0.80 | 0.333 +0.200 −0.225 | 15.20 +0.73 −0.69 | 5.299 +0.371 −0.456 | 80 +15 −13 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455689.76897 ± 0.0046, P 11.1896559 ± 0.000122 d, 106 ppm in the fold.

Kepler fit: 55 of 109 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.535 +0.083 −0.068 g/cm³, every a/R★ from it): Rp/R★ 0.01061 +0.00155 −0.00185, i 88.64 +0.97 −1.11°, b 0.363 +0.296 −0.257, a/R★ 15.24 +0.75 −0.68.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 29260 m/s, mass < 452.3 M Jup (95%), e held.

![Kepler-350 b folded, Kepler](figures/Kepler-350_b_kepler_fold.svg)

## Kepler-350 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 26.2) | — | 0.01829 +0.00048 −0.00046 | 88.50 +0.29 −0.26 | 0.548 +0.064 −0.084 | 20.90 +1.11 −1.10 | 5.607 +0.114 −0.099 | 334 +18 −16 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455695.33159 ± 0.00483, P 17.8484624 ± 0.000205 d, 311 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 23 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.535 +0.083 −0.068 g/cm³, every a/R★ from it): Rp/R★ 0.01671 +0.00084 −0.00086, i 88.45 +0.36 −0.26°, b 0.565 +0.072 −0.115, a/R★ 20.81 +1.02 −0.92.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 21510 m/s, mass < 372.9 M Jup (95%), e held.

![Kepler-350 c folded, Kepler](figures/Kepler-350_c_kepler_fold.svg)

## Kepler-350 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 21.7) | — | 0.01704 +0.00051 −0.00053 | 88.93 +0.29 −0.22 | 0.504 +0.079 −0.115 | 27.10 +1.54 −1.38 | 6.492 +0.204 −0.144 | 290 +18 −18 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455696.43778 ± 0.00542, P 26.1360859 ± 0.000337 d, 275 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.535 +0.083 −0.068 g/cm³, every a/R★ from it): Rp/R★ 0.01789 +0.00098 −0.00097, i 89.27 +0.43 −0.41°, b 0.345 +0.176 −0.206, a/R★ 26.83 +1.32 −1.19.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 22190 m/s, mass < 433.6 M Jup (95%), e held.

![Kepler-350 d folded, Kepler](figures/Kepler-350_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-350 b, Kepler-350 c, Kepler-350 d subtracted; 50,039 points over 1849.77 d, white noise 5804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.99672 d | 360400 | 0.401 | 79.91 | 0 | residue (0 transits with data) |
| 97.36042 d | 355700 | 0.401 | 79.78 | 0 | residue (0 transits with data) |
| 54.90565 d | 341200 | 0.401 | 77.26 | 0 | residue (0 transits with data) |
| 76.86791 d | 222200 | 0.401 | 62.51 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -30.8σ; another planet's transit or a gap's edge?)) |
| 61.96112 d | 201200 | 0.401 | 59.85 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-350 b, Kepler-350 c, Kepler-350 d subtracted; 677,985 points over 1459.46 d, white noise 189.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.123267 d | 34.83 | 8.86 | 8.834 | 406 | threshold |
| 1.041199 d | 18.01 | 10.1 | 8.475 | 1216 | alias (inconsistent depths: χ²/dof 1.2) |
| 9.369884 d | 47.98 | 7.76 | 6.573 | 133 | alias |
| 5.206017 d | 29.93 | 10.6 | 6.507 | 245 | alias |
| 6.246188 d | 34.27 | 9.85 | 6.501 | 205 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-350 b, Kepler-350 c, Kepler-350 d subtracted; 728,369 points over 5568.62 d, white noise 879.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.57022 d | 137.3 | 2.84 | 5.468 | 24 | candidate |
| 59.53867 d | 84.25 | 6.58 | 4.867 | 25 | candidate |
| 19.74786 d | 62.71 | 3.28 | 4.633 | 75 | alias |
| 33.8929 d | 79.64 | 3.81 | 4.585 | 41 | alias |
| 34.29654 d | 57.56 | 8.2 | 4.477 | 42 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

