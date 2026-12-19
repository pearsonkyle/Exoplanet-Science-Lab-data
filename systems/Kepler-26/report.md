# Kepler-26

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164833065 | 5 | 2 min | 80,684 | 2460313 to 2460559 |
| Kepler | kplr009757613 | 39 | 29 min, 59 s | 1,414,214 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 22.09 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.683 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 4.867 mmag (an upper bound).

## Kepler-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | 102 | 3.64 | 0.05003 +0.00059 −0.00076 | 88.88 +0.15 −0.11 | 0.573 +0.038 −0.057 | 29.43 +1.15 −0.90 | 2.809 +0.019 −0.019 | 2503 +59 −75 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 79 windows (the model integrates over the longer exposure).

**All missions on one line:** 102 times over 3.9 yr; T0 2455764.944458 ± 0.000604, P 12.28297544 ± 2.0e-5 d; χ²ᵣ 5.932, scatter 9.424 min (median error 3.64 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 758.03 d, half-amplitude 9.793 ± 0.521 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.17e-17.

![O − C of Kepler-26 b](figures/Kepler-26_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.317 +0.314 −0.288 g/cm³, every a/R★ from it): Rp/R★ 0.04944 +0.00086 −0.00090, i 89.00 +0.13 −0.12°, b 0.520 +0.049 −0.054, a/R★ 29.80 +0.91 −0.89.

**Velocities:** no velocities.

![Kepler-26 b folded, Kepler](figures/Kepler-26_b_kepler_fold.svg)

## Kepler-26 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | 64 | 5.05 | 0.04837 +0.00081 −0.00083 | 88.66 +0.06 −0.05 | 0.862 +0.010 −0.012 | 36.80 +1.23 −1.01 | 2.136 +0.036 −0.032 | 2340 +79 −80 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 51 windows (the model integrates over the longer exposure).

**All missions on one line:** 64 times over 3.9 yr; T0 2455776.441853 ± 0.000856, P 17.25123157 ± 3.6e-5 d; χ²ᵣ 3.782, scatter 9.78 min (median error 5.05 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 755.16 d, half-amplitude 10.56 ± 0.959 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 7.32e-8.

![O − C of Kepler-26 c](figures/Kepler-26_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.317 +0.314 −0.288 g/cm³, every a/R★ from it): Rp/R★ 0.04828 +0.00093 −0.00088, i 88.70 +0.06 −0.06°, b 0.846 +0.013 −0.014, a/R★ 37.37 +1.14 −1.12.

**Velocities:** no velocities.

![Kepler-26 c folded, Kepler](figures/Kepler-26_c_kepler_fold.svg)

## Kepler-26 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 350 | folded (SNR 22.4) | — | 0.01764 +0.00073 −0.00074 | 89.00 +0.64 −0.66 | 0.228 +0.140 −0.145 | 13.04 +0.41 −0.46 | 2.043 +0.076 −0.055 | 311 +26 −25 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 385 transits folded at one period: T0 2455695.76298 ± 0.00179, P 3.5438974 ± 0.000015 d, 314 ppm in the fold.

Kepler fit: 116 of 347 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.317 +0.314 −0.288 g/cm³, every a/R★ from it): Rp/R★ 0.01510 +0.00243 −0.00274, i 88.92 +0.71 −1.32°, b 0.246 +0.288 −0.162, a/R★ 13.01 +0.40 −0.39.

**Velocities:** no velocities.

![Kepler-26 d folded, Kepler](figures/Kepler-26_d_kepler_fold.svg)

## Kepler-26 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 24.7) | — | 0.04319 +0.00184 −0.00175 | 89.27 +0.03 −0.03 | 0.930 +0.007 −0.007 | 73.41 +2.48 −2.25 | 2.299 +0.067 −0.066 | 1865 +163 −148 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455672.15981 ± 0.00155, P 46.8277132 ± 0.000172 d, 1310 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.317 +0.314 −0.288 g/cm³, every a/R★ from it): Rp/R★ 0.04536 +0.00158 −0.00151, i 89.27 +0.03 −0.03°, b 0.929 +0.006 −0.007, a/R★ 72.72 +2.23 −2.17.

**Velocities:** no velocities.

![Kepler-26 e folded, Kepler](figures/Kepler-26_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-26 b, Kepler-26 c, Kepler-26 d, Kepler-26 e subtracted; 80,238 points over 246.343 d, white noise 22170 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.56327 d | 13110 | 1.53 | 6.527 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 29.12724 d | 15020 | 1.63 | 6.353 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 8, -2.8σ; another planet's transit or a gap's edge?)) |
| 39.12486 d | 8823 | 2.71 | 6.298 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 29.61652 d | 10720 | 1.5 | 5.745 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 20.5424 d | 9627 | 1.44 | 5.485 | 5 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (4765 and 16816 ppm): an eclipsing binary at 41.0848 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-26 b, Kepler-26 c, Kepler-26 d, Kepler-26 e subtracted; 1,410,542 points over 1459.46 d, white noise 2049 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.77757 d | 399.5 | 3.76 | 7.775 | 12 | threshold (one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 88.51253 d | 751.1 | 0.996 | 7.688 | 11 | candidate (one transit deviates (epoch 9, 5.1σ; another planet's transit or a gap's edge?)) |
| 35.37351 d | 205.1 | 3.45 | 6.681 | 36 | alias |
| 2.886888 d | 132.6 | 0.627 | 5.912 | 332 | candidate |
| 3.233025 d | 148.6 | 0.54 | 5.822 | 296 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-26 b, Kepler-26 c, Kepler-26 d, Kepler-26 e subtracted; 1,491,494 points over 5594.69 d, white noise 2069 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.77706 d | 399.8 | 3.76 | 7.982 | 13 | alias (one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 88.51605 d | 601.8 | 1.5 | 7.453 | 15 | candidate (one transit deviates (epoch 10, 5.5σ; another planet's transit or a gap's edge?)) |
| 96.94696 d | 418.9 | 2.97 | 6.918 | 12 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 9.0; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (602 and 224 ppm): an eclipsing binary at 193.8939 d?) |
| 35.37374 d | 202.7 | 3.45 | 6.792 | 39 | alias |
| 43.68807 d | 299.9 | 2.01 | 6.508 | 33 | unstable |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

