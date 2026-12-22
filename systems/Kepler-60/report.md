# Kepler-60

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158923465 | 9 | 30 min, 10 min, 2 min | 85,101 | 2458683 to 2460559 |
| Kepler | kplr006768394 | 27 | 29 min, 59 s | 680,357 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 9.107 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-60 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 22.3) | — | 0.01063 +0.00048 −0.00041 | 88.40 +1.02 −1.08 | 0.301 +0.194 −0.192 | 10.73 +0.46 −0.44 | 4.859 +0.264 −0.363 | 113 +11 −9 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455696.55036 ± 0.0036, P 7.1329750 ± 0.000061 d, 116 ppm in the fold.

Kepler fit: 88 of 176 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.482 +0.071 −0.059 g/cm³, every a/R★ from it): Rp/R★ 0.01238 +0.00096 −0.00088, i 87.65 +1.37 −0.96°, b 0.449 +0.168 −0.260, a/R★ 10.91 +0.51 −0.47.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 40910 m/s, mass < 525.7 M Jup (95%), e held.

![Kepler-60 b folded, Kepler](figures/Kepler-60_b_kepler_fold.svg)

## Kepler-60 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | folded (SNR 25) | — | 0.01280 +0.00052 −0.00046 | 87.12 +0.40 −0.41 | 0.635 +0.059 −0.072 | 12.56 +0.62 −0.60 | 4.291 +0.201 −0.208 | 164 +14 −12 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 151 transits folded at one period: T0 2455695.51805 ± 0.00359, P 8.9190255 ± 0.000076 d, 146 ppm in the fold.

Kepler fit: 69 of 138 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.482 +0.071 −0.059 g/cm³, every a/R★ from it): Rp/R★ 0.01265 +0.00098 −0.00092, i 87.04 +0.63 −0.43°, b 0.655 +0.073 −0.124, a/R★ 12.66 +0.60 −0.54.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 22990 m/s, mass < 282.9 M Jup (95%), e held.

![Kepler-60 c folded, Kepler](figures/Kepler-60_c_kepler_fold.svg)

## Kepler-60 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 13.8) | — | 0.01371 +0.00082 −0.00091 | 86.49 +0.21 −0.20 | 0.932 +0.011 −0.012 | 15.18 +0.74 −0.68 | 2.384 +0.119 −0.112 | 188 +23 −24 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455692.15509 ± 0.00198, P 11.8981731 ± 0.0000559 d, 124 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.482 +0.071 −0.059 g/cm³, every a/R★ from it): Rp/R★ 0.01430 +0.00150 −0.00209, i 86.53 +0.27 −0.21°, b 0.936 +0.016 −0.041, a/R★ 15.34 +0.72 −0.66.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 41800 m/s, mass < 658.6 M Jup (95%), e held.

![Kepler-60 d folded, Kepler](figures/Kepler-60_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-60 b, Kepler-60 c, Kepler-60 d subtracted; 84,651 points over 1875.84 d, white noise 7817 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.47345 d | 8297 | 3.47 | 6.478 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 70.29518 d | 7755 | 3.45 | 6.306 | 3 | candidate |
| 89.32811 d | 8531 | 3.45 | 6.208 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 84.99255 d | 4827 | 2.48 | 5.86 | 4 | candidate |
| 5.522157 d | 1490 | 2.38 | 5.63 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-60 b, Kepler-60 c, Kepler-60 d subtracted; 678,165 points over 1459.46 d, white noise 183.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 67.75732 d (343.8 ppm, SNR 9.037, 8 transits); 75.27691 d (343.7 ppm, SNR 8.897, 6 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75732 d | 343.8 | 0.855 | 9.037 | 8 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 21, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 7.2σ (616 and 87 ppm): an eclipsing binary at 135.5146 d?) |
| 75.27691 d | 343.7 | 0.913 | 8.897 | 6 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 19, 21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 5.9σ (561 and 123 ppm): an eclipsing binary at 150.5538 d?) |
| 65.47124 d | 295.4 | 0.868 | 8.383 | 7 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 22, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 5.1σ (110 and 468 ppm): an eclipsing binary at 130.9425 d?) |
| 41.8076 d | 239.5 | 0.884 | 8.27 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 34, 23.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 5.2σ (103 and 391 ppm): an eclipsing binary at 83.6152 d?) |
| 22.52955 d | 85.35 | 2.51 | 6.89 | 52 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 64, 17.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-60 b, Kepler-60 c, Kepler-60 d subtracted; 763,161 points over 5594.69 d, white noise 844.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.83617 d | 421 | 0.704 | 8.902 | 10 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 17, 21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 6.1σ (744 and 176 ppm): an eclipsing binary at 165.6723 d?) |
| 88.08236 d | 316.7 | 1.06 | 8.463 | 9 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 23.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.5σ; odd/even depths differ by 7.2σ (112 and 659 ppm): an eclipsing binary at 176.1647 d?) |
| 97.46935 d | 257.7 | 1.52 | 8.397 | 15 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 14, 24.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (123 and 421 ppm): an eclipsing binary at 194.9387 d?) |
| 41.80809 d | 204.2 | 1.04 | 8.034 | 19 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 34, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 4.7σ (98 and 336 ppm): an eclipsing binary at 83.6162 d?) |
| 75.27913 d | 173.1 | 2.16 | 7.438 | 20 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 20.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (258 and 85 ppm): an eclipsing binary at 150.5583 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

