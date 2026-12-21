# Kepler-137

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123415819 | 8 | 30 min, 2 min | 102,900 | 2458683 to 2460533 |
| Kepler | kplr007419318 | 31 | 29 min, 59 s | 898,076 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 3.848 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-137 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 66.8) | — | 0.01637 +0.00024 −0.00025 | 89.39 +0.39 −0.39 | 0.210 +0.123 −0.133 | 19.79 +0.37 −0.66 | 3.237 +0.026 −0.023 | 268 +8 −8 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455687.79870 ± 0.00286, P 8.4363872 ± 0.0000568 d, 275 ppm in the fold.

Kepler fit: 76 of 151 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.062 +0.125 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.01644 +0.00035 −0.00036, i 89.37 +0.40 −0.36°, b 0.218 +0.113 −0.135, a/R★ 19.80 +0.39 −0.58.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 6638 m/s, mass < 61.97 M Jup (95%), e held.

![Kepler-137 b folded, Kepler](figures/Kepler-137_b_kepler_fold.svg)

## Kepler-137 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | 69 | 4.95 | 0.02358 +0.00026 −0.00022 | 88.72 +0.08 −0.08 | 0.747 +0.020 −0.022 | 33.48 +1.12 −1.14 | 2.998 +0.023 −0.024 | 556 +12 −10 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**All missions on one line:** 69 times over 3.9 yr; T0 2455722.592960 ± 0.000355, P 18.73576190 ± 1.9e-5 d; χ²ᵣ 0.9799, scatter 4.975 min (median error 4.95 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3365 ± 2890 ms/yr (ΔBIC 2.875).

![O − C of Kepler-137 c](figures/Kepler-137_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.062 +0.125 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.02337 +0.00027 −0.00027, i 88.74 +0.04 −0.07°, b 0.741 +0.018 −0.014, a/R★ 33.70 +0.67 −0.98.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3641 m/s, mass < 43.91 M Jup (95%), e held.

![Kepler-137 c folded, Kepler](figures/Kepler-137_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-137 b, Kepler-137 c subtracted; 102,412 points over 1849.77 d, white noise 3986 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.03159 d | 3377 | 0.864 | 6.6 | 3 | alias |
| 94.0615 d | 2762 | 1.18 | 6.296 | 3 | alias |
| 95.38531 d | 2604 | 3.2 | 6.241 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 77.21668 d | 2603 | 3.2 | 6.222 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 13.52517 d | 1506 | 1.08 | 5.728 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-137 b, Kepler-137 c subtracted; 895,689 points over 1470.42 d, white noise 130.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.53915 d | 241.3 | 1.51 | 12.61 | 15 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 54.7; odd/even depths differ by 4.7σ; odd/even depths differ by 4.3σ (327 and 158 ppm): an eclipsing binary at 163.0783 d?) |
| 70.5417 d | 232.3 | 1.47 | 11.48 | 16 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 47.2; odd/even depths differ by 5.5σ; odd/even depths differ by 5.1σ (359 and 148 ppm): an eclipsing binary at 141.0834 d?) |
| 79.10388 d | 224.7 | 1.4 | 11.02 | 14 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 52.6) |
| 89.14094 d | 236.4 | 1.35 | 10.96 | 11 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 24.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.1σ (132 and 356 ppm): an eclipsing binary at 178.2819 d?) |
| 40.76975 d | 158.6 | 1.44 | 10.95 | 26 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 33.2; odd/even depths differ by 6.2σ; odd/even depths differ by 6.4σ (243 and 58 ppm): an eclipsing binary at 81.5395 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-137 b, Kepler-137 c subtracted; 998,555 points over 5579.6 d, white noise 592 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.54119 d | 258.6 | 1.01 | 11.23 | 10 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 22.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 6.7σ (412 and 111 ppm): an eclipsing binary at 171.0824 d?) |
| 79.10912 d | 245.8 | 1.16 | 11.19 | 13 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 57.0; odd/even depths differ by 4.4σ) |
| 86.74888 d | 244.9 | 1.19 | 11.11 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 11, 22.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 7.7σ (437 and 94 ppm): an eclipsing binary at 173.4978 d?) |
| 81.54346 d | 197.4 | 1.67 | 10.87 | 20 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 35.0; odd/even depths differ by 5.5σ; odd/even depths differ by 4.4σ (292 and 130 ppm): an eclipsing binary at 163.0869 d?; odd/even transits offset by -37.3 min (4.7σ): an eccentric eclipsing binary at 163.0869 d?) |
| 94.24906 d | 238.6 | 1.45 | 10.84 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 10, 21.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 7.2σ (75 and 391 ppm): an eclipsing binary at 188.4981 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

