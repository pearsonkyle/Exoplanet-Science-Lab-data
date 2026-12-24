# Kepler-24

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122376177 | 3 | 2 min | 53,063 | 2460313 to 2460533 |
| Kepler | kplr003231341 | 26 | 29 min, 59 s | 703,997 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 28.31 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.451 mmag (an upper bound).

## Kepler-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 26) | — | 0.01745 +0.00060 −0.00052 | 89.31 +0.49 −0.61 | 0.175 +0.150 −0.123 | 14.54 +0.70 −0.63 | 4.246 +0.205 −0.211 | 305 +21 −18 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455690.34171 ± 0.00323, P 8.1450921 ± 0.0000625 d, 334 ppm in the fold.

Kepler fit: 74 of 148 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.919 +0.145 −0.129 g/cm³, every a/R★ from it): Rp/R★ 0.01864 +0.00121 −0.00125, i 89.26 +0.52 −0.74°, b 0.195 +0.191 −0.137, a/R★ 14.77 +0.74 −0.73.

**Velocities:** no velocities.

![Kepler-24 b folded, Kepler](figures/Kepler-24_b_kepler_fold.svg)

## Kepler-24 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 26) | — | 0.01945 +0.00068 −0.00066 | 89.13 +0.56 −0.50 | 0.307 +0.159 −0.193 | 20.01 +0.92 −0.96 | 4.532 +0.184 −0.162 | 378 +27 −25 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455698.26150 ± 0.00405, P 12.3335311 ± 0.000119 d, 361 ppm in the fold.

Kepler fit: 49 of 98 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.919 +0.145 −0.129 g/cm³, every a/R★ from it): Rp/R★ 0.01878 +0.00144 −0.00141, i 88.59 +0.65 −0.43°, b 0.481 +0.134 −0.217, a/R★ 19.48 +0.97 −0.96.

**Velocities:** no velocities.

![Kepler-24 c folded, Kepler](figures/Kepler-24_c_kepler_fold.svg)

## Kepler-24 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 277 | folded (SNR 13.4) | — | 0.01252 +0.00070 −0.00086 | 87.23 +1.28 −0.81 | 0.478 +0.119 −0.210 | 9.86 +0.54 −0.50 | 2.934 +0.212 −0.187 | 157 +18 −21 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 300 transits folded at one period: T0 2455695.85321 ± 0.00256, P 4.2443498 ± 0.0000258 d, 140 ppm in the fold.

Kepler fit: 137 of 274 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.919 +0.145 −0.129 g/cm³, every a/R★ from it): Rp/R★ 0.01375 +0.00225 −0.00218, i 87.04 +1.77 −1.44°, b 0.497 +0.225 −0.300, a/R★ 9.57 +0.48 −0.47.

**Velocities:** no velocities.

![Kepler-24 d folded, Kepler](figures/Kepler-24_d_kepler_fold.svg)

## Kepler-24 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 15.1) | — | 0.02004 +0.00083 −0.00085 | 88.24 +0.15 −0.16 | 0.818 +0.030 −0.036 | 26.55 +1.45 −1.39 | 3.327 +0.190 −0.146 | 401 +34 −33 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455699.68565 ± 0.0027, P 18.9984556 ± 0.000122 d, 316 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.919 +0.145 −0.129 g/cm³, every a/R★ from it): Rp/R★ 0.02066 +0.00143 −0.00153, i 88.10 +0.16 −0.14°, b 0.864 +0.025 −0.042, a/R★ 25.98 +1.29 −1.28.

**Velocities:** no velocities.

![Kepler-24 e folded, Kepler](figures/Kepler-24_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-24 b, Kepler-24 c, Kepler-24 d, Kepler-24 e subtracted; 52,778 points over 220.279 d, white noise 30530 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.94. Listed: 45.51123 d (36820 ppm, SNR 12.53, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.51123 d | 36820 | 1.89 | 12.53 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (15394 and 46727 ppm): an eclipsing binary at 91.0225 d?) |
| 40.92374 d | 32330 | 1.6 | 12.02 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.5σ (14114 and 49322 ppm): an eclipsing binary at 81.8475 d?) |
| 32.38274 d | 29600 | 1.74 | 11.34 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.5σ (9778 and 37425 ppm): an eclipsing binary at 64.7655 d?) |
| 42.86417 d | 30450 | 1.6 | 11.31 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.2σ (10798 and 49308 ppm): an eclipsing binary at 85.7283 d?) |
| 34.10592 d | 29840 | 1.74 | 11.3 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (3742 and 37932 ppm): an eclipsing binary at 68.2118 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-24 b, Kepler-24 c, Kepler-24 d, Kepler-24 e subtracted; 702,147 points over 1459.46 d, white noise 411.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.09406 d | 184.4 | 1.96 | 6.161 | 53 | alias (one transit deviates (epoch 40, 4.2σ; another planet's transit or a gap's edge?)) |
| 97.56721 d | 200.2 | 6.01 | 6.046 | 13 | candidate (one transit deviates (epoch 14, 4.1σ; another planet's transit or a gap's edge?)) |
| 14.9891 d | 163.3 | 1.31 | 5.614 | 61 | alias |
| 2.080938 d | 42.05 | 2.31 | 5.078 | 568 | alias |
| 2.457112 d | 80.52 | 0.718 | 5.071 | 187 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-24 b, Kepler-24 c, Kepler-24 d, Kepler-24 e subtracted; 755,261 points over 5568.63 d, white noise 431.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.35553 d | 238.1 | 3.26 | 5.959 | 19 | candidate |
| 30.54396 d | 188.9 | 1.66 | 5.131 | 42 | candidate |
| 33.38958 d | 152 | 2.94 | 5.11 | 37 | alias |
| 42.39574 d | 260 | 1.19 | 4.85 | 21 | alias |
| 40.81316 d | 104 | 5.3 | 4.331 | 30 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 131, 7.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
