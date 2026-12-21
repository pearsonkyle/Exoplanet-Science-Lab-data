# Kepler-378

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271354634 | 9 | 30 min, 2 min | 130,091 | 2458683 to 2460559 |
| Kepler | kplr009718066 | 28 | 29 min, 59 s | 772,675 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.89 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.314 mmag (an upper bound).

## Kepler-378 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 16.6) | — | 0.01142 +0.00043 −0.00039 | 88.61 +0.07 −0.07 | 0.842 +0.017 −0.021 | 34.59 +1.26 −1.16 | 1.997 +0.072 −0.072 | 130 +10 −9 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455667.48527 ± 0.0018, P 16.0923034 ± 0.0000699 d, 96.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.046 +0.333 −0.280 g/cm³, every a/R★ from it): Rp/R★ 0.01201 +0.00056 −0.00055, i 88.62 +0.07 −0.07°, b 0.835 +0.019 −0.021, a/R★ 34.68 +1.22 −1.10.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 668.4 m/s, mass < 7.114 M Jup (95%), e held.

![Kepler-378 b folded, Kepler](figures/Kepler-378_b_kepler_fold.svg)

## Kepler-378 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.06) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 11.7) | — | 0.00980 +0.00045 −0.00047 | 89.13 +0.06 −0.05 | 0.782 +0.027 −0.036 | 51.20 +1.71 −1.75 | 2.754 +0.155 −0.121 | 96 +9 −9 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455685.56473 ± 0.00249, P 28.9058977 ± 0.000174 d, 74.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.046 +0.333 −0.280 g/cm³, every a/R★ from it): Rp/R★ 0.00985 +0.00097 −0.00095, i 89.08 +0.09 −0.07°, b 0.827 +0.048 −0.073, a/R★ 51.24 +1.80 −1.62.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 1027 m/s, mass < 13.38 M Jup (95%), e held.

![Kepler-378 c folded, Kepler](figures/Kepler-378_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-378 b, Kepler-378 c subtracted; 129,559 points over 1875.82 d, white noise 3035 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.07088 d | 2034 | 1.2 | 5.911 | 3 | candidate |
| 97.29438 d | 1490 | 1.97 | 5.815 | 3 | candidate |
| 7.203099 d | 739.2 | 0.754 | 5.51 | 26 | alias |
| 5.750096 d | 723.5 | 0.547 | 5.228 | 32 | alias |
| 1.317577 d | 294.3 | 0.79 | 5.19 | 138 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-378 b, Kepler-378 c subtracted; 769,610 points over 1437.39 d, white noise 116.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.71533 d | 341.4 | 0.67 | 12.1 | 5 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 9, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ) |
| 85.1687 d | 203.2 | 0.941 | 11.15 | 7 | threshold (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 49.4; odd/even depths differ by 6.6σ; odd/even depths differ by 3.8σ (124 and 262 ppm): an eclipsing binary at 170.3374 d?) |
| 81.99981 d | 203.6 | 1.11 | 10.92 | 9 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 42.1; odd/even depths differ by 10.3σ; odd/even depths differ by 7.0σ (51 and 313 ppm): an eclipsing binary at 163.9996 d?) |
| 99.69746 d | 122 | 2.84 | 9.496 | 11 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 37.5; odd/even depths differ by 5.2σ; odd/even depths differ by 5.7σ (73 and 228 ppm): an eclipsing binary at 199.3949 d?) |
| 29.81957 d | 94.09 | 1.21 | 9.396 | 28 | unstable (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 11.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-378 b, Kepler-378 c subtracted; 899,296 points over 5605.67 d, white noise 405.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.71544 d | 334 | 0.701 | 12.84 | 9 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 9, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ) |
| 81.99956 d | 180.1 | 1.44 | 11.14 | 15 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 23.9; odd/even depths differ by 7.9σ; odd/even depths differ by 7.1σ (50 and 271 ppm): an eclipsing binary at 163.9991 d?) |
| 85.17314 d | 141.4 | 1.46 | 10.19 | 20 | threshold (inconsistent depths: χ²/dof 25.3; odd/even depths differ by 5.7σ; odd/even depths differ by 5.3σ (62 and 210 ppm): an eclipsing binary at 170.3463 d?) |
| 29.81955 d | 94.4 | 1.21 | 9.956 | 32 | unstable (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 11.5) |
| 90.99408 d | 147.6 | 1.49 | 9.947 | 14 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 20.6; odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (218 and 69 ppm): an eclipsing binary at 181.9882 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

