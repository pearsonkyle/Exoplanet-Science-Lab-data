# Kepler-49

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137555411 | 4 | 2 min | 72,985 | 2460313 to 2460559 |
| Kepler | kplr005364071 | 39 | 29 min, 59 s | 1,414,224 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 20.66 ppt. ZTF r: 7.675 d in 1 of 2 seasons (not reliable), rms beyond its errors 3.957 mmag (an upper bound).

## Kepler-49 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 174 | 158 | 6 | 0.03900 +0.00052 −0.00046 | 89.38 +0.38 −0.33 | 0.234 +0.113 −0.138 | 21.52 +0.46 −0.70 | 2.588 +0.022 −0.020 | 1521 +41 −36 | ok, 158 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 120 windows (the model integrates over the longer exposure).

**All missions on one line:** 158 times over 4.0 yr; T0 2455774.098961 ± 0.000495, P 7.20386851 ± 9.2e-6 d; χ²ᵣ 2.442, scatter 10.21 min (median error 6 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 363.8 d, half-amplitude 9.598 ± 0.696 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 4e-21.

![O − C of Kepler-49 b](figures/Kepler-49_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.572 +0.235 −0.251 g/cm³, every a/R★ from it): Rp/R★ 0.03998 +0.00089 −0.00083, i 89.57 +0.29 −0.32°, b 0.162 +0.114 −0.109, a/R★ 21.40 +0.46 −0.51.

**Velocities:** no velocities.

![Kepler-49 b folded, Kepler](figures/Kepler-49_b_kepler_fold.svg)

## Kepler-49 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | folded (SNR 45) | — | 0.03352 +0.00067 −0.00071 | 88.72 +0.12 −0.12 | 0.631 +0.037 −0.041 | 28.25 +1.00 −0.99 | 2.421 +0.037 −0.041 | 1124 +45 −47 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455690.35597 ± 0.00208, P 10.9127600 ± 0.0000539 d, 986 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 89 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.572 +0.235 −0.251 g/cm³, every a/R★ from it): Rp/R★ 0.03563 +0.00099 −0.00095, i 88.67 +0.09 −0.10°, b 0.654 +0.038 −0.039, a/R★ 28.23 +0.61 −0.68.

**Velocities:** no velocities.

![Kepler-49 c folded, Kepler](figures/Kepler-49_c_kepler_fold.svg)

## Kepler-49 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 482 | folded (SNR 50.8) | — | 0.02660 +0.00064 −0.00072 | 87.37 +0.43 −0.41 | 0.503 +0.059 −0.072 | 10.94 +0.36 −0.40 | 1.618 +0.031 −0.032 | 708 +35 −38 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 528 transits folded at one period: T0 2455693.07112 ± 0.00139, P 2.5765695 ± 0.00000848 d, 681 ppm in the fold.

Kepler fit: 121 of 481 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.572 +0.235 −0.251 g/cm³, every a/R★ from it): Rp/R★ 0.02564 +0.00165 −0.00160, i 88.51 +0.97 −0.89°, b 0.281 +0.166 −0.181, a/R★ 10.78 +0.23 −0.26.

**Velocities:** no velocities.

![Kepler-49 d folded, Kepler](figures/Kepler-49_d_kepler_fold.svg)

## Kepler-49 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 21.8) | — | 0.02808 +0.00078 −0.00074 | 88.91 +0.07 −0.07 | 0.774 +0.022 −0.030 | 40.57 +1.54 −1.40 | 2.372 +0.070 −0.064 | 789 +44 −41 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455699.51235 ± 0.00201, P 18.5961421 ± 0.0000889 d, 626 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 51 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.572 +0.235 −0.251 g/cm³, every a/R★ from it): Rp/R★ 0.02899 +0.00156 −0.00141, i 88.93 +0.07 −0.07°, b 0.750 +0.040 −0.042, a/R★ 40.27 +0.86 −0.97.

**Velocities:** no velocities.

![Kepler-49 e folded, Kepler](figures/Kepler-49_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-49 b, Kepler-49 c, Kepler-49 d, Kepler-49 e subtracted; 72,619 points over 246.344 d, white noise 22680 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.931537 d | 6606 | 1.69 | 5.963 | 11 | unstable |
| 10.88604 d | 7269 | 1.26 | 5.292 | 9 | residue |
| 3.831914 d | 5739 | 0.665 | 5.214 | 27 | alias |
| 1.745925 d | 3379 | 0.868 | 5.186 | 59 | unstable |
| 3.4991 d | 4393 | 0.939 | 4.909 | 29 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-49 b, Kepler-49 c, Kepler-49 d, Kepler-49 e subtracted; 1,410,764 points over 1459.46 d, white noise 2002 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Listed: 85.17115 d (868.2 ppm, SNR 12.58, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17115 d | 868.2 | 1.72 | 12.58 | 16 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 40.3) |
| 89.85678 d | 1044 | 1.16 | 11.23 | 11 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 56.6; odd/even depths differ by 5.0σ; odd/even depths differ by 4.7σ (624 and 1506 ppm): an eclipsing binary at 179.7136 d?) |
| 66.8902 d | 821.7 | 1.24 | 10.91 | 18 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 14, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.2σ (426 and 1204 ppm): an eclipsing binary at 133.7804 d?) |
| 92.79414 d | 1215 | 1.28 | 10.51 | 7 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 10, 20.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 5.7σ (557 and 1939 ppm): an eclipsing binary at 185.5883 d?) |
| 56.37388 d | 606.2 | 1.38 | 9.529 | 22 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-49 b, Kepler-49 c, Kepler-49 d, Kepler-49 e subtracted; 1,484,064 points over 5594.69 d, white noise 2008 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Listed: 85.1714 d (869.3 ppm, SNR 12.99, 18 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.1714 d | 869.3 | 1.72 | 12.99 | 18 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 37.7) |
| 89.85696 d | 1029 | 1.16 | 11.38 | 13 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 50.3; odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (607 and 1499 ppm): an eclipsing binary at 179.7139 d?) |
| 66.89128 d | 754 | 1.46 | 11.15 | 20 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 14, 22.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (379 and 1116 ppm): an eclipsing binary at 133.7826 d?) |
| 91.03033 d | 748.1 | 1.62 | 9.972 | 13 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 10, 21.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (225 and 1324 ppm): an eclipsing binary at 182.0607 d?) |
| 56.37431 d | 617.2 | 1.38 | 9.966 | 25 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, 23.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.3σ (836 and 429 ppm): an eclipsing binary at 112.7486 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

