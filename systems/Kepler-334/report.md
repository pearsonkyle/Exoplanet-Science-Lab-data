# Kepler-334

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394479 | 12 | 30 min, 10 min, 2 min | 86,016 | 2458683 to 2460559 |
| Kepler | kplr010130039 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.858 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-334 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 26.8) | — | 0.00919 +0.00027 −0.00030 | 89.37 +0.41 −0.61 | 0.146 +0.137 −0.094 | 13.10 +0.32 −0.33 | 3.166 +0.072 −0.077 | 84 +5 −5 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 249 transits folded at one period: T0 2455686.57939 ± 0.00277, P 5.4703321 ± 0.0000357 d, 88 ppm in the fold.

Kepler fit: 114 of 228 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.130 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.00815 +0.00072 −0.00077, i 88.83 +0.81 −0.95°, b 0.267 +0.219 −0.183, a/R★ 13.13 +0.39 −0.35.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 2694 m/s, mass < 24.14 M Jup (95%), e held.

![Kepler-334 b folded, Kepler](figures/Kepler-334_b_kepler_fold.svg)

## Kepler-334 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.3) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 32.5) | — | 0.01215 +0.00023 −0.00023 | 89.52 +0.31 −0.30 | 0.199 +0.115 −0.129 | 23.53 +0.49 −0.67 | 4.098 +0.048 −0.041 | 148 +6 −6 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 109 transits folded at one period: T0 2455694.16446 ± 0.00371, P 12.7579939 ± 0.000111 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.130 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.01205 +0.00047 −0.00054, i 89.53 +0.32 −0.38°, b 0.190 +0.152 −0.126, a/R★ 23.09 +0.68 −0.62.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 1757 m/s, mass < 21.09 M Jup (95%), e held.

![Kepler-334 c folded, Kepler](figures/Kepler-334_c_kepler_fold.svg)

## Kepler-334 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 20.3) | — | 0.01363 +0.00040 −0.00039 | 88.67 +0.06 −0.07 | 0.852 +0.014 −0.016 | 36.76 +1.20 −1.30 | 2.869 +0.078 −0.073 | 186 +11 −11 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455681.32551 ± 0.00246, P 25.0984702 ± 0.000145 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.130 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.01394 +0.00060 −0.00069, i 88.68 +0.07 −0.06°, b 0.834 +0.021 −0.024, a/R★ 36.25 +1.06 −0.97.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 1621 m/s, mass < 24.35 M Jup (95%), e held.

![Kepler-334 d folded, Kepler](figures/Kepler-334_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-334 b, Kepler-334 c, Kepler-334 d subtracted; 85,521 points over 1875.84 d, white noise 2442 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.48158 d | 9366 | 4.91 | 31.42 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 37.4σ; another planet's transit or a gap's edge?)) |
| 69.00159 d | 9396 | 4.52 | 29.86 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 37.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.3σ; odd/even depths differ by 44.5σ (31950 and 766 ppm): an eclipsing binary at 138.0032 d?) |
| 63.86159 d | 7133 | 4.52 | 27.45 | 5 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 541.7; odd/even depths differ by 24.5σ; odd/even depths differ by 24.6σ (1775 and 14717 ppm): an eclipsing binary at 127.7232 d?) |
| 94.09307 d | 7356 | 4.52 | 26.56 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 41.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.6σ; odd/even depths differ by 10.6σ (8978 and 2052 ppm): an eclipsing binary at 188.1861 d?) |
| 70.27811 d | 5610 | 5.8 | 26.32 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 41.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.1σ; odd/even depths differ by 16.0σ (8492 and 1568 ppm): an eclipsing binary at 140.5562 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-334 b, Kepler-334 c, Kepler-334 d subtracted; 678,356 points over 1470.43 d, white noise 92.89 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.145883 d | 56.25 | 0.553 | 9.772 | 140 | threshold |
| 96.11008 d | 87.4 | 4.92 | 7.994 | 13 | threshold |
| 1.572941 d | 32.92 | 0.521 | 7.827 | 273 | alias (odd/even depths differ by 4.6σ; odd/even depths differ by 5.7σ (10 and 58 ppm): an eclipsing binary at 3.1459 d?) |
| 1.479917 d | 6.041 | 8.89 | 6.35 | 860 | alias (inconsistent depths: χ²/dof 1.4) |
| 0.7864681 d | 13.45 | 0.978 | 6.21 | 559 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 3.3σ; odd/even depths differ by 4.3σ (5 and 23 ppm): an eclipsing binary at 1.5729 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-334 b, Kepler-334 c, Kepler-334 d subtracted; 764,259 points over 5605.67 d, white noise 459.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.90704 d | 58.42 | 4.18 | 6.16 | 25 | alias (inconsistent depths: χ²/dof 4.4) |
| 33.85053 d | 38.58 | 4.9 | 6.022 | 43 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 31, 7.8σ; another planet's transit or a gap's edge?)) |
| 45.24654 d | 46.03 | 3.43 | 5.46 | 33 | candidate |
| 38.62763 d | 42.36 | 3.54 | 5.238 | 38 | alias (one transit deviates (epoch 17, 5.6σ; another planet's transit or a gap's edge?)) |
| 61.94939 d | 42 | 4.49 | 4.888 | 26 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

