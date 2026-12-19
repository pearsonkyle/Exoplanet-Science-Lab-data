# Kepler-249

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272942100 | 7 | 2 min, 10 min | 114,610 | 2459420 to 2460559 |
| Kepler | kplr007907423 | 31 | 29 min, 59 s | 1,038,146 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 25.65 ppt. ZTF g: no period in 6 seasons, rms beyond its errors 7.338 mmag (an upper bound). ZTF r: 8.283 d in 1 of 6 seasons (not reliable), rms beyond its errors 5.914 mmag (an upper bound).

## Kepler-249 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 30.9) | — | 0.02035 +0.00057 −0.00052 | 88.61 +0.78 −0.57 | 0.340 +0.117 −0.186 | 14.02 +0.60 −0.66 | 1.733 +0.039 −0.040 | 414 +23 −21 | ok, 191 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 404 transits folded at one period: T0 2455678.27970 ± 0.00153, P 3.3065455 ± 0.0000123 d, 408 ppm in the fold.

Kepler fit: 191 of 382 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.631 +0.677 −0.618 g/cm³, every a/R★ from it): Rp/R★ 0.01934 +0.00144 −0.00141, i 88.90 +0.70 −0.78°, b 0.267 +0.179 −0.171, a/R★ 13.88 +0.65 −0.65.

**Velocities:** no velocities.

![Kepler-249 b folded, Kepler](figures/Kepler-249_b_kepler_fold.svg)

## Kepler-249 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 38.9) | — | 0.02678 +0.00068 −0.00065 | 88.90 +0.35 −0.30 | 0.447 +0.094 −0.126 | 23.31 +1.23 −1.15 | 2.155 +0.053 −0.053 | 717 +37 −35 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455676.01561 ± 0.00193, P 7.1136909 ± 0.0000333 d, 663 ppm in the fold.

Kepler fit: 87 of 173 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.631 +0.677 −0.618 g/cm³, every a/R★ from it): Rp/R★ 0.02843 +0.00125 −0.00145, i 88.94 +0.58 −0.36°, b 0.432 +0.130 −0.237, a/R★ 23.14 +1.08 −1.08.

**Velocities:** no velocities.

![Kepler-249 c folded, Kepler](figures/Kepler-249_c_kepler_fold.svg)

## Kepler-249 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 26.3) | — | 0.02607 +0.00054 −0.00055 | 89.07 +0.12 −0.11 | 0.632 +0.042 −0.054 | 38.73 +1.96 −1.76 | 2.450 +0.045 −0.042 | 680 +29 −28 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455671.97060 ± 0.00211, P 15.3684401 ± 0.0000786 d, 606 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 46 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.631 +0.677 −0.618 g/cm³, every a/R★ from it): Rp/R★ 0.02635 +0.00096 −0.00091, i 89.02 +0.12 −0.11°, b 0.665 +0.048 −0.060, a/R★ 38.67 +1.80 −1.80.

**Velocities:** no velocities.

![Kepler-249 d folded, Kepler](figures/Kepler-249_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-249 b, Kepler-249 c, Kepler-249 d subtracted; 114,171 points over 1139.21 d, white noise 28340 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.741846 d | 12870 | 0.103 | 6.138 | 59 | candidate |
| 44.77367 d | 13870 | 1.49 | 5.952 | 4 | candidate |
| 4.265514 d | 5632 | 0.828 | 5.889 | 42 | candidate |
| 4.790538 d | 3915 | 2.01 | 5.864 | 37 | candidate |
| 14.64337 d | 6467 | 1.79 | 5.23 | 12 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-249 b, Kepler-249 c, Kepler-249 d subtracted; 1,035,499 points over 1426.42 d, white noise 1847 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.74894 d | 530.7 | 2.35 | 8.014 | 11 | threshold (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 10, 6.7σ; another planet's transit or a gap's edge?)) |
| 5.933958 d | 141.5 | 0.991 | 6.082 | 119 | alias (odd/even depths differ by 3.0σ) |
| 2.227859 d | 62.28 | 1.56 | 5.505 | 557 | alias |
| 3.055192 d | 110.5 | 0.625 | 5.258 | 226 | alias |
| 2.96696 d | 129.3 | 0.428 | 5.17 | 232 | alias (odd/even depths differ by 3.5σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-249 b, Kepler-249 c, Kepler-249 d subtracted; 1,150,123 points over 5594.7 d, white noise 1952 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.74906 d | 518 | 2.51 | 8.318 | 14 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 10, 6.2σ; another planet's transit or a gap's edge?)) |
| 95.04039 d | 350.5 | 2.71 | 6.265 | 13 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 11, 6.9σ; another planet's transit or a gap's edge?)) |
| 32.26122 d | 191.1 | 2.74 | 6.201 | 45 | candidate (one transit deviates (epoch 32, 7.3σ; another planet's transit or a gap's edge?)) |
| 34.23371 d | 189.6 | 2.8 | 6.096 | 43 | alias (one transit deviates (epoch 30, 6.7σ; another planet's transit or a gap's edge?)) |
| 2.227862 d | 63.12 | 1.56 | 5.677 | 639 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

