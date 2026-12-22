# Kepler-226

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63204017 | 2 | 2 min | 33,678 | 2460507 to 2460559 |
| Kepler | kplr010601284 | 27 | 29 min, 59 s | 680,369 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 22.31 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 3.368 mmag (an upper bound).

## Kepler-226 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 319 | folded (SNR 23.1) | — | 0.01742 +0.00050 −0.00055 | 89.21 +0.56 −0.72 | 0.156 +0.137 −0.112 | 11.28 +0.41 −0.38 | 2.665 +0.086 −0.093 | 303 +18 −19 | ok, 158 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 342 transits folded at one period: T0 2455694.23854 ± 0.00219, P 3.9410431 ± 0.0000205 d, 273 ppm in the fold.

Kepler fit: 158 of 316 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.833 +0.217 −0.197 g/cm³, every a/R★ from it): Rp/R★ 0.01640 +0.00161 −0.00150, i 87.78 +1.33 −0.97°, b 0.446 +0.184 −0.266, a/R★ 11.46 +0.44 −0.43.

**Velocities:** no velocities.

![Kepler-226 b folded, Kepler](figures/Kepler-226_b_kepler_fold.svg)

## Kepler-226 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 230 | folded (SNR 50.1) | — | 0.02591 +0.00060 −0.00058 | 89.26 +0.49 −0.62 | 0.184 +0.142 −0.123 | 14.10 +0.38 −0.43 | 2.910 +0.060 −0.070 | 671 +31 −30 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455694.89827 ± 0.00258, P 5.3495679 ± 0.0000327 d, 644 ppm in the fold.

Kepler fit: 116 of 231 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.833 +0.217 −0.197 g/cm³, every a/R★ from it): Rp/R★ 0.02479 +0.00105 −0.00093, i 89.18 +0.56 −0.62°, b 0.202 +0.150 −0.137, a/R★ 14.05 +0.53 −0.52.

**Velocities:** no velocities.

![Kepler-226 c folded, Kepler](figures/Kepler-226_c_kepler_fold.svg)

## Kepler-226 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 150 | folded (SNR 10.9) | — | 0.01252 +0.00084 −0.00089 | 89.28 +0.50 −0.65 | 0.232 +0.210 −0.161 | 18.49 +0.83 −0.71 | 3.259 +0.168 −0.242 | 157 +22 −21 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 168 transits folded at one period: T0 2455695.61502 ± 0.00341, P 8.1090347 ± 0.0000655 d, 157 ppm in the fold.

Kepler fit: 75 of 150 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.833 +0.217 −0.197 g/cm³, every a/R★ from it): Rp/R★ 0.01014 +0.00575 −0.00378, i 87.22 +1.77 −3.11°, b 0.895 +0.988 −0.570, a/R★ 18.54 +0.70 −0.69.

**Velocities:** no velocities.

![Kepler-226 d folded, Kepler](figures/Kepler-226_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-226 b, Kepler-226 c, Kepler-226 d subtracted; 33,516 points over 52.654 d, white noise 25440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5156253 d | 6619 | 0.184 | 5.304 | 92 | candidate |
| 0.6618388 d | 5486 | 0.331 | 5.08 | 68 | candidate |
| 1.93127 d | 6549 | 0.626 | 5.049 | 25 | candidate |
| 1.248901 d | 5500 | 0.543 | 4.934 | 39 | candidate |
| 1.150653 d | 4697 | 0.731 | 4.932 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-226 b, Kepler-226 c, Kepler-226 d subtracted; 678,501 points over 1459.46 d, white noise 454.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.19503 d | 206.2 | 7.31 | 6.552 | 15 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 1, 6.9σ; another planet's transit or a gap's edge?)) |
| 1.697759 d | 159.3 | 0.21 | 5.95 | 260 | alias |
| 4.907442 d | 79.81 | 1.85 | 5.246 | 256 | alias |
| 0.6785017 d | 54.27 | 0.526 | 5.071 | 646 | alias |
| 1.866764 d | 96.74 | 0.456 | 5.065 | 232 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-226 b, Kepler-226 c, Kepler-226 d subtracted; 712,381 points over 5594.69 d, white noise 462.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.19503 d | 205.7 | 7.31 | 6.537 | 16 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 1, 6.9σ; another planet's transit or a gap's edge?)) |
| 3.400815 d | 145.1 | 0.432 | 5.501 | 144 | alias |
| 5.170338 d | 161.3 | 0.511 | 5.334 | 92 | residue |
| 15.10763 d | 117.5 | 2.7 | 5.305 | 87 | alias |
| 0.6784986 d | 62.5 | 0.411 | 5.168 | 715 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

