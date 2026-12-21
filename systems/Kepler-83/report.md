# Kepler-83

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123416515 | 5 | 2 min | 81,240 | 2458683 to 2460533 |
| Kepler | kplr007870390 | 30 | 29 min, 59 s | 909,609 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 28.01 ppt. ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-83 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 51) | — | 0.04050 +0.00191 −0.00119 | 89.02 +0.64 −0.77 | 0.478 +0.218 −0.292 | 27.69 +3.05 −4.96 | 2.501 +0.063 −0.047 | 1640 +158 −95 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455692.64781 ± 0.00215, P 9.7704500 ± 0.0000498 d, 1530 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 63 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.099 +0.492 −0.918 g/cm³, every a/R★ from it): Rp/R★ 0.04048 +0.00114 −0.00120, i 88.99 +0.22 −0.34°, b 0.486 +0.109 −0.096, a/R★ 27.45 +1.06 −2.22.

**Velocities:** no velocities.

![Kepler-83 b folded, Kepler](figures/Kepler-83_b_kepler_fold.svg)

## Kepler-83 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 28.8) | — | 0.03255 +0.00196 −0.00095 | 89.51 +0.34 −0.73 | 0.357 +0.340 −0.243 | 42.19 +2.83 −9.30 | 3.532 +0.100 −0.100 | 1060 +131 −61 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455704.22020 ± 0.00288, P 20.0902474 ± 0.000138 d, 1050 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 31 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.099 +0.492 −0.918 g/cm³, every a/R★ from it): Rp/R★ 0.03350 +0.00097 −0.00086, i 89.72 +0.19 −0.32°, b 0.216 +0.219 −0.143, a/R★ 44.39 +1.71 −3.60.

**Velocities:** no velocities.

![Kepler-83 c folded, Kepler](figures/Kepler-83_c_kepler_fold.svg)

## Kepler-83 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| Kepler | 223 | folded (SNR 36.5) | — | 0.03006 +0.00082 −0.00080 | 89.15 +0.59 −0.89 | 0.267 +0.221 −0.181 | 17.78 +0.76 −1.67 | 2.199 +0.054 −0.038 | 903 +50 −47 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 247 transits folded at one period: T0 2455693.21580 ± 0.00192, P 5.1698128 ± 0.0000236 d, 841 ppm in the fold.

Kepler fit: 112 of 223 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 4.099 +0.492 −0.918 g/cm³, every a/R★ from it): Rp/R★ 0.02736 +0.00166 −0.00183, i 88.57 +0.65 −0.60°, b 0.449 +0.151 −0.199, a/R★ 17.96 +0.69 −1.45.

**Velocities:** no velocities.

![Kepler-83 d folded, Kepler](figures/Kepler-83_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-83 b, Kepler-83 c, Kepler-83 d subtracted; 80,825 points over 1849.78 d, white noise 28660 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.39861 d | 9353 | 4.37 | 6.444 | 4 | untested |
| 4.663396 d | 6959 | 1.26 | 6.042 | 22 | unstable |
| 11.39976 d | 11120 | 0.908 | 5.947 | 11 | candidate |
| 34.97472 d | 7513 | 7.15 | 5.929 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 36.93694 d | 14630 | 1.33 | 5.541 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-83 b, Kepler-83 c, Kepler-83 d subtracted; 907,339 points over 1459.46 d, white noise 2841 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Listed: 85.19285 d (1049 ppm, SNR 11.7, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.19285 d | 1049 | 2.21 | 11.7 | 15 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 55.4) |
| 42.59833 d | 596.5 | 2.22 | 9.447 | 29 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 30.7; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (212 and 962 ppm): an eclipsing binary at 85.1967 d?) |
| 90.20417 d | 915.2 | 2.27 | 9.132 | 12 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 24.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 70.08343 d | 812.9 | 1.9 | 8.919 | 16 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 14, 25.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (481 and 1235 ppm): an eclipsing binary at 140.1669 d?) |
| 98.18542 d | 839.4 | 2.31 | 8.87 | 13 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 25.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (284 and 1617 ppm): an eclipsing binary at 196.3708 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-83 b, Kepler-83 c, Kepler-83 d subtracted; 988,584 points over 5568.62 d, white noise 3082 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20637 d | 961.7 | 2.41 | 11.23 | 16 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 49.3) |
| 42.59832 d | 596.9 | 2.22 | 9.365 | 32 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 27.2; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (215 and 960 ppm): an eclipsing binary at 85.1966 d?) |
| 75.94389 d | 889.5 | 2.12 | 9.039 | 14 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, 25.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.1σ (1988 and 322 ppm): an eclipsing binary at 151.8878 d?) |
| 90.20452 d | 889.3 | 2.24 | 8.689 | 13 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 22.5σ; another planet's transit or a gap's edge?)) |
| 81.78205 d | 641.1 | 3 | 8.431 | 16 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 12, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (386 and 865 ppm): an eclipsing binary at 163.5641 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

