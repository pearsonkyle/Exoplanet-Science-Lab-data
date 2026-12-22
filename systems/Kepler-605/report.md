# Kepler-605

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158423850 | 5 | 2 min | 84,973 | 2460313 to 2460559 |
| Kepler | kplr007595157 | 26 | 29 min, 59 s | 669,778 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 21.44 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.408 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0.4285 mmag (an upper bound).

## Kepler-605 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 365 | folded (SNR 33.6) | — | 0.01632 +0.00037 −0.00034 | 85.58 +0.23 −0.26 | 0.826 +0.016 −0.018 | 10.71 +0.39 −0.40 | 1.435 +0.030 −0.027 | 266 +12 −11 | ok, 364 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 406 transits folded at one period: T0 2455692.88068 ± 0.00125, P 3.3835440 ± 0.00001 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.014 +0.246 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01500 +0.00073 −0.00079, i 85.61 +0.30 −0.30°, b 0.820 +0.028 −0.040, a/R★ 10.68 +0.42 −0.39.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 27870 m/s, mass < 222.2 M Jup (95%), e held.

![Kepler-605 b folded, Kepler](figures/Kepler-605_b_kepler_fold.svg)

## Kepler-605 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 533 | folded (SNR 15.2) | — | 0.00841 +0.00052 −0.00049 | 87.05 +1.44 −0.94 | 0.440 +0.122 −0.207 | 8.45 +0.35 −0.31 | 1.943 +0.109 −0.130 | 71 +9 −8 | ok, 267 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 580 transits folded at one period: T0 2455694.60721 ± 0.00145, P 2.3589601 ± 0.00000814 d, 75.1 ppm in the fold.

Kepler fit: 267 of 533 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.014 +0.246 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.00843 +0.00101 −0.00108, i 86.88 +1.97 −1.49°, b 0.461 +0.208 −0.292, a/R★ 8.40 +0.33 −0.30.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 17670 m/s, mass < 121.3 M Jup (95%), e held.

![Kepler-605 c folded, Kepler](figures/Kepler-605_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-605 b, Kepler-605 c subtracted; 84,515 points over 246.344 d, white noise 17780 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.38. Listed: 66.14808 d (15140 ppm, SNR 10.02, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.14808 d | 15140 | 7.56 | 10.02 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 49.61106 d | 15140 | 7.56 | 10.02 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 26.13887 d | 20290 | 0.857 | 9.19 | 5 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, 6.0σ; another planet's transit or a gap's edge?)) |
| 25.14616 d | 32430 | 0.464 | 8.505 | 3 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (42248 and 13993 ppm): an eclipsing binary at 50.2923 d?) |
| 25.68137 d | 23570 | 0.55 | 7.613 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (5207 and 30909 ppm): an eclipsing binary at 51.3627 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-605 b, Kepler-605 c subtracted; 668,091 points over 1459.45 d, white noise 194.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.0004 d | 359.3 | 0.508 | 7.764 | 8 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 80.04874 d | 151.9 | 2.37 | 6.598 | 17 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 10, 6.8σ; another planet's transit or a gap's edge?)) |
| 68.8118 d | 116.4 | 3.38 | 6.06 | 17 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?)) |
| 62.8349 d | 123.6 | 1.93 | 5.65 | 22 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 5.0; odd/even depths differ by 3.2σ; odd/even depths differ by 3.4σ (48 and 196 ppm): an eclipsing binary at 125.6698 d?) |
| 1.462315 d | 38 | 0.501 | 5.253 | 295 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-605 b, Kepler-605 c subtracted; 752,935 points over 5594.69 d, white noise 198.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.24163 d | 158.7 | 2.14 | 6.436 | 18 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 10, 6.4σ; another planet's transit or a gap's edge?)) |
| 68.81275 d | 113.5 | 3.67 | 6.152 | 19 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 12, 4.9σ; another planet's transit or a gap's edge?)) |
| 88.31739 d | 95.8 | 4.9 | 5.446 | 16 | alias |
| 42.19248 d | 88.58 | 2.26 | 4.95 | 33 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 21, 7.0σ; another planet's transit or a gap's edge?)) |
| 89.49313 d | 82.96 | 4.93 | 4.871 | 15 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

