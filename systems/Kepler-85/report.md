# Kepler-85

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159580705 | 4 | 2 min | 64,609 | 2460313 to 2460533 |
| Kepler | kplr008950568 | 27 | 29 min, 59 s | 680,344 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 21.07 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 13.89 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-85 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 146 | folded (SNR 22.8) | — | 0.01969 +0.00006 −0.00003 | 88.03 +0.25 −0.22 | 0.586 +0.047 −0.060 | 17.06 +0.70 −0.64 | 3.118 +0.108 −0.128 | 388 +3 −1 | ok, 146 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455695.30442 ± 0.00326, P 8.3053312 ± 0.0000642 d, 264 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 55 windows (the model integrates over the longer exposure).

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.752 +0.171 −0.183 g/cm³, every a/R★ from it): Rp/R★ 0.01980 +0.00019 −0.00011, i 88.20 +0.27 −0.27°, b 0.579 +0.077 −0.074, a/R★ 18.56 +0.59 −0.67.

**Velocities:** no velocities.

![Kepler-85 b folded, Kepler](figures/Kepler-85_b_kepler_fold.svg)

## Kepler-85 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 24.7) | — | 0.01815 +0.00048 −0.00044 | 89.65 +0.25 −0.34 | 0.152 +0.142 −0.106 | 24.54 +0.65 −0.76 | 3.896 +0.114 −0.106 | 329 +17 −16 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 109 transits folded at one period: T0 2455698.21550 ± 0.003, P 12.5136215 ± 0.0000891 d, 361 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.752 +0.171 −0.183 g/cm³, every a/R★ from it): Rp/R★ 0.01958 +0.00093 −0.00087, i 89.36 +0.42 −0.43°, b 0.273 +0.179 −0.178, a/R★ 24.39 +0.77 −0.88.

**Velocities:** no velocities.

![Kepler-85 c folded, Kepler](figures/Kepler-85_c_kepler_fold.svg)

## Kepler-85 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 8.85) | — | 0.01221 +0.00065 −0.00061 | 89.66 +0.22 −0.31 | 0.185 +0.167 −0.123 | 31.23 +1.17 −1.05 | 4.307 +0.174 −0.178 | 149 +16 −15 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455702.97119 ± 0.00531, P 17.9131338 ± 0.000226 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.752 +0.171 −0.183 g/cm³, every a/R★ from it): Rp/R★ 0.01079 +0.00328 −0.00267, i 88.82 +0.70 −1.76°, b 0.636 +0.944 −0.371, a/R★ 30.98 +0.98 −1.12.

**Velocities:** no velocities.

![Kepler-85 d folded, Kepler](figures/Kepler-85_d_kepler_fold.svg)

## Kepler-85 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 9.67) | — | 0.01416 +0.00079 −0.00091 | 89.26 +0.23 −0.16 | 0.520 +0.091 −0.158 | 40.21 +1.76 −1.61 | 4.160 +0.305 −0.230 | 201 +23 −25 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455691.72248 ± 0.00459, P 25.2150367 ± 0.000275 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.752 +0.171 −0.183 g/cm³, every a/R★ from it): Rp/R★ 0.01337 +0.00147 −0.00160, i 89.62 +0.26 −0.35°, b 0.258 +0.230 −0.182, a/R★ 38.91 +1.23 −1.41.

**Velocities:** no velocities.

![Kepler-85 e folded, Kepler](figures/Kepler-85_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-85 b, Kepler-85 c, Kepler-85 d, Kepler-85 e subtracted; 64,197 points over 220.275 d, white noise 19360 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.17949 d | 3492 | 0.984 | 5.712 | 43 | alias |
| 4.359154 d | 4561 | 1.14 | 5.663 | 22 | candidate |
| 13.87559 d | 8551 | 1.06 | 5.357 | 6 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.243064 d | 1840 | 2.07 | 5.302 | 72 | candidate |
| 3.110113 d | 5707 | 0.466 | 5.187 | 28 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-85 b, Kepler-85 c, Kepler-85 d, Kepler-85 e subtracted; 678,389 points over 1459.46 d, white noise 340.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.26834 d | 339.9 | 2.19 | 7.642 | 18 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 16, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (211 and 483 ppm): an eclipsing binary at 130.5367 d?) |
| 91.68934 d | 186.2 | 6.15 | 6.855 | 14 | alias (one transit deviates (epoch 15, 4.0σ; another planet's transit or a gap's edge?)) |
| 24.92324 d | 176.9 | 2.38 | 6.749 | 47 | residue (inconsistent depths: χ²/dof 2.2) |
| 4.154062 d | 72.94 | 1.75 | 5.927 | 291 | residue (inconsistent depths: χ²/dof 1.4) |
| 5.143456 d | 59.7 | 3.06 | 5.883 | 245 | alias (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-85 b, Kepler-85 c, Kepler-85 d, Kepler-85 e subtracted; 742,938 points over 5568.63 d, white noise 1456 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.26794 d | 312.8 | 2.8 | 8.201 | 19 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 16, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (190 and 444 ppm): an eclipsing binary at 130.5359 d?) |
| 67.1331 d | 221.4 | 4.41 | 8.039 | 21 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 15, 9.7σ; another planet's transit or a gap's edge?)) |
| 99.10735 d | 366.6 | 2.87 | 7.8 | 12 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 13.2) |
| 91.68818 d | 182.1 | 6.78 | 7.385 | 15 | alias (inconsistent depths: χ²/dof 4.1) |
| 44.20129 d | 306 | 1.44 | 7.051 | 29 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

