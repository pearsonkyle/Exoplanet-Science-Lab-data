# Kepler-85

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159580705 | 4 | 2 min | 64,609 | 2460313 to 2460533 |
| Kepler | kplr008950568 | 27 | 29 min, 59 s | 680,344 | 2454965 to 2456424 |

## Kepler-85 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 146 | folded (SNR 22.1) | — | 0.01974 +0.00017 −0.00007 | 88.09 +0.25 −0.23 | 0.602 +0.064 −0.068 | 18.16 +0.71 −0.72 | 2.893 +0.157 −0.215 | 390 +7 −3 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455695.30442 ± 0.00326, P 8.3053312 ± 0.0000643 d, 261 ppm in the fold.

Kepler fit: 73 of 146 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-85 b folded, Kepler](figures/Kepler-85_b_kepler_fold.svg)

## Kepler-85 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 24.9) | — | 0.01786 +0.00045 −0.00041 | 89.71 +0.21 −0.30 | 0.122 +0.122 −0.088 | 24.11 +0.76 −0.70 | 3.982 +0.124 −0.124 | 319 +16 −14 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 109 transits folded at one period: T0 2455698.21550 ± 0.00293, P 12.5136215 ± 0.000087 d, 366 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-85 c folded, Kepler](figures/Kepler-85_c_kepler_fold.svg)

## Kepler-85 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 8.82) | — | 0.01223 +0.00062 −0.00063 | 89.70 +0.20 −0.29 | 0.161 +0.156 −0.108 | 31.20 +1.03 −1.05 | 4.340 +0.151 −0.152 | 150 +16 −15 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455702.97119 ± 0.00533, P 17.9131698 ± 0.000227 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-85 d folded, Kepler](figures/Kepler-85_d_kepler_fold.svg)

## Kepler-85 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 9.43) | — | 0.01416 +0.00082 −0.00089 | 89.25 +0.24 −0.16 | 0.526 +0.088 −0.155 | 40.19 +1.84 −1.53 | 4.154 +0.282 −0.238 | 200 +24 −24 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455691.72248 ± 0.00471, P 25.2150826 ± 0.000282 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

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

