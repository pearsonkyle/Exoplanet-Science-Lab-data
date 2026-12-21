# Kepler-235

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120765183 | 2 | 2 min | 34,484 | 2460480 to 2460533 |
| Kepler | kplr004139816 | 28 | 29 min, 59 s | 908,456 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 145.2 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.446 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.145 mmag (an upper bound).

## Kepler-235 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 344 | folded (SNR 60) | — | 0.03765 +0.00051 −0.00063 | 87.55 +0.47 −0.38 | 0.519 +0.055 −0.079 | 12.17 +0.58 −0.52 | 1.889 +0.022 −0.018 | 1418 +39 −47 | ok, 345 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 384 transits folded at one period: T0 2455693.06441 ± 0.00163, P 3.3402221 ± 0.0000129 d, 1350 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 181 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.049 +0.408 −0.334 g/cm³, every a/R★ from it): Rp/R★ 0.03754 +0.00117 −0.00128, i 87.68 +0.52 −0.42°, b 0.493 +0.069 −0.101, a/R★ 12.16 +0.52 −0.46.

**Velocities:** no velocities.

![Kepler-235 b folded, Kepler](figures/Kepler-235_b_kepler_fold.svg)

## Kepler-235 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 12.3) | — | 0.02089 +0.00087 −0.00090 | 88.35 +0.26 −0.21 | 0.612 +0.054 −0.073 | 21.25 +0.95 −0.88 | 2.307 +0.085 −0.087 | 436 +37 −37 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 166 transits folded at one period: T0 2455697.28102 ± 0.00192, P 7.8249841 ± 0.0000357 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.049 +0.408 −0.334 g/cm³, every a/R★ from it): Rp/R★ 0.01988 +0.00238 −0.00269, i 89.13 +0.61 −0.72°, b 0.328 +0.266 −0.231, a/R★ 21.45 +0.92 −0.82.

**Velocities:** no velocities.

![Kepler-235 c folded, Kepler](figures/Kepler-235_c_kepler_fold.svg)

## Kepler-235 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 28.4) | — | 0.03643 +0.00079 −0.00090 | 89.09 +0.12 −0.11 | 0.629 +0.047 −0.059 | 39.53 +1.87 −1.62 | 3.186 +0.086 −0.067 | 1327 +59 −65 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455702.63875 ± 0.00266, P 20.0604403 ± 0.000127 d, 1220 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.049 +0.408 −0.334 g/cm³, every a/R★ from it): Rp/R★ 0.03545 +0.00118 −0.00139, i 89.11 +0.12 −0.10°, b 0.622 +0.048 −0.059, a/R★ 40.18 +1.72 −1.53.

**Velocities:** no velocities.

![Kepler-235 d folded, Kepler](figures/Kepler-235_d_kepler_fold.svg)

## Kepler-235 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 17.4) | — | 0.03051 +0.00092 −0.00100 | 89.62 +0.12 −0.09 | 0.456 +0.089 −0.125 | 69.64 +3.52 −3.24 | 4.678 +0.113 −0.123 | 931 +57 −60 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455691.00072 ± 0.00399, P 46.1842871 ± 0.000437 d, 893 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.049 +0.408 −0.334 g/cm³, every a/R★ from it): Rp/R★ 0.03152 +0.00121 −0.00144, i 89.56 +0.09 −0.07°, b 0.539 +0.072 −0.101, a/R★ 70.06 +2.99 −2.66.

**Velocities:** no velocities.

![Kepler-235 e folded, Kepler](figures/Kepler-235_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-235 b, Kepler-235 c, Kepler-235 d, Kepler-235 e subtracted; 34,246 points over 53.2487 d, white noise 101900 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.99382 d | 78140 | 3.75 | 7.88 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 15.91113 d | 65820 | 2.74 | 7.418 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 12.97064 d | 40190 | 3.34 | 6.899 | 4 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 3, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.7σ (24814 and 69358 ppm): an eclipsing binary at 25.9413 d?) |
| 15.58015 d | 75040 | 1 | 6.656 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (49628 and 184476 ppm): an eclipsing binary at 31.1603 d?) |
| 16.49211 d | 96160 | 1.31 | 6.493 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (49991 and 166914 ppm): an eclipsing binary at 32.9842 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-235 b, Kepler-235 c, Kepler-235 d, Kepler-235 e subtracted; 906,413 points over 1459.46 d, white noise 3497 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.22374 d | 867.7 | 1.87 | 7.782 | 14 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?)) |
| 85.65208 d | 724.3 | 2.45 | 7.621 | 14 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (1263 and 321 ppm): an eclipsing binary at 171.3042 d?) |
| 72.58506 d | 791.9 | 1.82 | 7.335 | 15 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (1154 and 413 ppm): an eclipsing binary at 145.1701 d?) |
| 93.44915 d | 820.7 | 1.82 | 7.268 | 14 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?)) |
| 88.06966 d | 852.6 | 1.79 | 7.113 | 12 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 1, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (1697 and 315 ppm): an eclipsing binary at 176.1393 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-235 b, Kepler-235 c, Kepler-235 d, Kepler-235 e subtracted; 941,031 points over 5568.63 d, white noise 3610 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.22391 d | 873.6 | 1.87 | 7.741 | 14 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 11.0σ; another planet's transit or a gap's edge?)) |
| 72.58475 d | 807.4 | 1.82 | 7.36 | 16 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1190 and 403 ppm): an eclipsing binary at 145.1695 d?) |
| 85.65244 d | 668.5 | 2.45 | 7.02 | 14 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 1, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (1150 and 330 ppm): an eclipsing binary at 171.3049 d?) |
| 75.78724 d | 613.9 | 2.33 | 6.542 | 15 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (895 and 273 ppm): an eclipsing binary at 151.5745 d?) |
| 41.55769 d | 439.5 | 2.37 | 6.513 | 32 | unstable (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 2, 12.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

