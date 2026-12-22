# Kepler-394

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27777414 | 4 | 2 min | 67,583 | 2460368 to 2460584 |
| Kepler | kplr012120307 | 27 | 29 min, 59 s | 680,369 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 19.57 ppt. ZTF g: 25.55 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 10.34 d in 1 of 11 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-394 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 154 | folded (SNR 13.3) | — | 0.01240 +0.00068 −0.00072 | 89.21 +0.54 −0.65 | 0.225 +0.174 −0.156 | 16.16 +0.61 −0.64 | 3.691 +0.174 −0.168 | 154 +17 −17 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455692.16870 ± 0.00319, P 8.0050778 ± 0.0000607 d, 153 ppm in the fold.

Kepler fit: 77 of 154 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.217 +0.180 −0.131 g/cm³, every a/R★ from it): Rp/R★ 0.01501 +0.00117 −0.00121, i 89.14 +0.60 −0.79°, b 0.241 +0.222 −0.166, a/R★ 16.04 +0.75 −0.60.

**Velocities:** no velocities.

![Kepler-394 b folded, Kepler](figures/Kepler-394_b_kepler_fold.svg)

## Kepler-394 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 11.5) | — | 0.01359 +0.00061 −0.00071 | 88.70 +0.45 −0.29 | 0.492 +0.091 −0.156 | 21.68 +1.10 −0.97 | 3.784 +0.194 −0.153 | 185 +17 −19 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455688.61587 ± 0.00337, P 12.1305909 ± 0.000097 d, 164 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.217 +0.180 −0.131 g/cm³, every a/R★ from it): Rp/R★ 0.01273 +0.00231 −0.00217, i 88.37 +1.12 −0.59°, b 0.602 +0.212 −0.409, a/R★ 21.16 +0.99 −0.79.

**Velocities:** no velocities.

![Kepler-394 c folded, Kepler](figures/Kepler-394_c_kepler_fold.svg)

## Kepler-394 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 12.2) | — | 0.01260 +0.00077 −0.00088 | 87.53 +0.80 −0.53 | 0.557 +0.100 −0.164 | 12.95 +0.65 −0.60 | 2.807 +0.223 −0.212 | 159 +20 −21 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 241 transits folded at one period: T0 2455694.58164 ± 0.0025, P 5.6135987 ± 0.0000333 d, 132 ppm in the fold.

Kepler fit: 113 of 225 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.217 +0.180 −0.131 g/cm³, every a/R★ from it): Rp/R★ 0.01618 +0.00204 −0.00222, i 86.70 +1.26 −0.50°, b 0.741 +0.087 −0.282, a/R★ 12.66 +0.59 −0.47.

**Velocities:** no velocities.

![Kepler-394 d folded, Kepler](figures/Kepler-394_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-394 b, Kepler-394 c, Kepler-394 d subtracted; 67,256 points over 216.64 d, white noise 19290 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.098806 d | 12390 | 0.456 | 7.325 | 13 | candidate |
| 1.072078 d | 3447 | 0.473 | 5.487 | 90 | candidate |
| 9.599223 d | 5916 | 1.35 | 5.476 | 11 | candidate |
| 2.161018 d | 6180 | 0.295 | 5.443 | 44 | candidate |
| 0.872105 d | 2906 | 0.522 | 5.251 | 105 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-394 b, Kepler-394 c, Kepler-394 d subtracted; 678,396 points over 1459.46 d, white noise 378.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.81929 d | 195.5 | 1.07 | 6.042 | 35 | candidate (one transit deviates (epoch 81, 4.9σ; another planet's transit or a gap's edge?)) |
| 4.831516 d | 83.25 | 1.22 | 5.38 | 171 | alias |
| 4.434959 d | 79.39 | 1.13 | 5.138 | 151 | candidate |
| 4.156556 d | 90.8 | 0.797 | 5.13 | 108 | candidate |
| 2.157604 d | 69.49 | 0.697 | 5.072 | 208 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-394 b, Kepler-394 c, Kepler-394 d subtracted; 745,992 points over 5619.82 d, white noise 383.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.83152 d | 82.89 | 1.21 | 5.357 | 190 | alias |
| 3.383187 d | 92.62 | 0.634 | 5.152 | 157 | alias |
| 4.434902 d | 82.4 | 1.04 | 5.128 | 139 | alias |
| 2.157601 d | 69.41 | 0.697 | 5.071 | 252 | alias |
| 3.180254 d | 71.06 | 0.935 | 4.984 | 171 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

