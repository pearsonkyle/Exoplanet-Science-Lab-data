# Kepler-54

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271262203 | 8 | 2 min, 10 min | 134,222 | 2459391 to 2460559 |
| Kepler | kplr007455287 | 27 | 29 min, 59 s | 680,360 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 37.76 ppt. ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-54 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 29.7) | — | 0.02548 +0.00053 −0.00050 | 89.75 +0.18 −0.26 | 0.098 +0.100 −0.069 | 21.87 +0.66 −0.83 | 2.845 +0.109 −0.084 | 649 +28 −25 | ok, 157 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455692.13210 ± 0.00296, P 8.0108198 ± 0.0000563 d, 609 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 57 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.513 +0.429 −0.396 g/cm³, every a/R★ from it): Rp/R★ 0.02584 +0.00090 −0.00099, i 89.67 +0.24 −0.32°, b 0.132 +0.126 −0.097, a/R★ 22.84 +0.90 −0.89.

**Velocities:** no velocities.

![Kepler-54 b folded, Kepler](figures/Kepler-54_b_kepler_fold.svg)

## Kepler-54 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 13.8) | — | 0.01822 +0.00066 −0.00070 | 89.78 +0.15 −0.23 | 0.117 +0.113 −0.081 | 29.82 +0.99 −1.15 | 3.113 +0.112 −0.099 | 332 +24 −25 | ok, 103 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455688.66824 ± 0.00432, P 12.0713306 ± 0.000124 d, 281 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 37 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.513 +0.429 −0.396 g/cm³, every a/R★ from it): Rp/R★ 0.01743 +0.00153 −0.00151, i 89.62 +0.26 −0.39°, b 0.197 +0.201 −0.133, a/R★ 30.02 +1.18 −1.17.

**Velocities:** no velocities.

![Kepler-54 c folded, Kepler](figures/Kepler-54_c_kepler_fold.svg)

## Kepler-54 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 13.1) | — | 0.02318 +0.00116 −0.00108 | 89.38 +0.22 −0.14 | 0.514 +0.101 −0.175 | 47.64 +2.48 −2.24 | 2.978 +0.184 −0.173 | 537 +55 −49 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455699.17304 ± 0.00246, P 20.9957958 ± 0.000123 d, 489 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.513 +0.429 −0.396 g/cm³, every a/R★ from it): Rp/R★ 0.02227 +0.00159 −0.00172, i 89.32 +0.28 −0.20°, b 0.518 +0.136 −0.211, a/R★ 43.42 +1.70 −1.69.

**Velocities:** no velocities.

![Kepler-54 d folded, Kepler](figures/Kepler-54_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-54 b, Kepler-54 c, Kepler-54 d subtracted; 133,748 points over 1168.55 d, white noise 37900 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.43461 d | 32000 | 1.69 | 6.914 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 58.38334 d | 35140 | 1.02 | 6.702 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 80.44546 d | 38060 | 1.56 | 6.641 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 61.53464 d | 38410 | 1.43 | 6.46 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 6.862726 d | 14460 | 0.349 | 5.637 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-54 b, Kepler-54 c, Kepler-54 d subtracted; 678,560 points over 1459.46 d, white noise 668.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.008984 d | 252.2 | 1.94 | 8.819 | 156 | residue (inconsistent depths: χ²/dof 2.2) |
| 12.07797 d | 289.1 | 2.05 | 8.421 | 102 | residue (inconsistent depths: χ²/dof 2.3) |
| 76.86571 d | 1088 | 1.18 | 8.205 | 8 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 8.0σ (2981 and 500 ppm): an eclipsing binary at 153.7314 d?) |
| 69.56096 d | 955.1 | 0.755 | 7.508 | 7 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 4.6σ (1694 and 518 ppm): an eclipsing binary at 139.1219 d?) |
| 36.24016 d | 560.4 | 1.36 | 7.462 | 31 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 28, 12.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-54 b, Kepler-54 c, Kepler-54 d subtracted; 812,636 points over 5594.69 d, white noise 2578 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.008988 d | 259.1 | 1.96 | 9.39 | 180 | residue (inconsistent depths: χ²/dof 2.2) |
| 12.07793 d | 264 | 2.43 | 8.607 | 120 | residue (inconsistent depths: χ²/dof 2.4) |
| 76.86571 d | 1117 | 1.11 | 8.511 | 10 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.4σ (3132 and 514 ppm): an eclipsing binary at 153.7314 d?) |
| 60.12265 d | 980.3 | 0.848 | 8.035 | 10 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 17, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ) |
| 95.32121 d | 1283 | 0.636 | 8.021 | 5 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 3.9σ (2118 and 821 ppm): an eclipsing binary at 190.6424 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

