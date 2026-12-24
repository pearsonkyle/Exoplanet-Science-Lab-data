# Kepler-231

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27006192 | 6 | 2 min | 97,460 | 2460313 to 2460584 |
| Kepler | kplr012066335 | 25 | 29 min, 59 s | 577,865 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 24.76 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 6.375 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.786 mmag (an upper bound).

## Kepler-231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 23.4) | — | 0.03136 +0.00112 −0.00099 | 88.20 +0.11 −0.11 | 0.875 +0.014 −0.019 | 27.91 +1.31 −1.22 | 1.508 +0.050 −0.053 | 984 +71 −61 | ok, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455693.98789 ± 0.00119, P 10.0652968 ± 0.0000284 d, 749 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 4.055 +0.599 −0.550 g/cm³, every a/R★ from it): Rp/R★ 0.03195 +0.00122 −0.00100, i 88.21 +0.11 −0.12°, b 0.871 +0.016 −0.020, a/R★ 27.90 +1.31 −1.32.

**Velocities:** no velocities.

![Kepler-231 b folded, Kepler](figures/Kepler-231_b_kepler_fold.svg)

## Kepler-231 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 31.3) | — | 0.03225 +0.00081 −0.00075 | 89.11 +0.11 −0.10 | 0.661 +0.048 −0.057 | 42.66 +2.02 −1.76 | 2.730 +0.091 −0.090 | 1040 +53 −48 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455694.27513 ± 0.00228, P 19.2714515 ± 0.000104 d, 967 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 20 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 4.055 +0.599 −0.550 g/cm³, every a/R★ from it): Rp/R★ 0.03212 +0.00088 −0.00088, i 89.15 +0.12 −0.11°, b 0.641 +0.052 −0.061, a/R★ 43.02 +2.02 −2.04.

**Velocities:** no velocities.

![Kepler-231 c folded, Kepler](figures/Kepler-231_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-231 b, Kepler-231 c subtracted; 96,906 points over 271.475 d, white noise 25030 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.71. Listed: 74.49936 d (36560 ppm, SNR 12.02, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.49936 d | 36560 | 1.96 | 12.02 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 79.00391 d | 36250 | 1.52 | 11.42 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 62.74922 d | 31100 | 1.29 | 10.27 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (41158 and 18500 ppm): an eclipsing binary at 125.4984 d?) |
| 94.13313 d | 29380 | 1.5 | 10.26 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -2.9σ; another planet's transit or a gap's edge?)) |
| 39.50255 d | 22630 | 1.55 | 9.264 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.4σ (35570 and 3818 ppm): an eclipsing binary at 79.0051 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-231 b, Kepler-231 c subtracted; 576,253 points over 1459.46 d, white noise 507.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.2627 d | 424.6 | 2.36 | 7.179 | 19 | threshold |
| 24.28223 d | 357.2 | 1.12 | 6.63 | 23 | candidate |
| 16.81516 d | 288.6 | 1.07 | 6.39 | 30 | alias |
| 6.846086 d | 201.8 | 0.797 | 5.899 | 52 | alias (one transit deviates (epoch 164, 3.8σ; another planet's transit or a gap's edge?)) |
| 5.434785 d | 151 | 1.11 | 5.845 | 114 | candidate (one transit deviates (epoch 261, -2.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-231 b, Kepler-231 c subtracted; 673,425 points over 5619.82 d, white noise 527.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.60581 d | 433.3 | 1.04 | 5.872 | 18 | alias |
| 34.58585 d | 343.4 | 1.16 | 5.334 | 22 | alias |
| 42.14116 d | 346.5 | 1.24 | 5.241 | 22 | alias |
| 43.65027 d | 309.1 | 1.62 | 5.098 | 32 | candidate |
| 32.57765 d | 337.8 | 0.977 | 5.034 | 15 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
