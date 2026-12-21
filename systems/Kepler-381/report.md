# Kepler-381

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164884235 | 11 | 2 min | 190,690 | 2458683 to 2460559 |
| Kepler | kplr008013439 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.096 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-381 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 223 | folded (SNR 26.1) | — | 0.00575 +0.00019 −0.00019 | 87.25 +0.68 −0.51 | 0.467 +0.074 −0.105 | 9.72 +0.37 −0.33 | 3.953 +0.129 −0.133 | 33 +2 −2 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455688.26258 ± 0.00331, P 5.6290268 ± 0.0000439 d, 33.1 ppm in the fold.

Kepler fit: 112 of 223 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.541 +0.055 −0.046 g/cm³, every a/R★ from it): Rp/R★ 0.00603 +0.00039 −0.00039, i 88.47 +1.03 −1.12°, b 0.259 +0.185 −0.174, a/R★ 9.68 +0.32 −0.28.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 607.4 m/s, mass < 5.89 M Jup (95%), e held.

![Kepler-381 b folded, Kepler](figures/Kepler-381_b_kepler_fold.svg)

## Kepler-381 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 18.4) | — | 0.00693 +0.00025 −0.00024 | 87.27 +0.14 −0.15 | 0.822 +0.019 −0.021 | 17.27 +0.55 −0.54 | 3.455 +0.124 −0.138 | 48 +4 −3 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455689.20332 ± 0.00287, P 13.3916039 ± 0.0000905 d, 38.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.541 +0.055 −0.046 g/cm³, every a/R★ from it): Rp/R★ 0.00690 +0.00059 −0.00060, i 87.15 +0.16 −0.16°, b 0.862 +0.031 −0.041, a/R★ 17.24 +0.57 −0.51.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 806.4 m/s, mass < 10.38 M Jup (95%), e held.

![Kepler-381 c folded, Kepler](figures/Kepler-381_c_kepler_fold.svg)

## Kepler-381 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 17.5) | — | 0.00712 +0.00041 −0.00037 | 85.76 +0.17 −0.16 | 0.925 +0.010 −0.010 | 12.51 +0.43 −0.36 | 2.013 +0.105 −0.102 | 51 +6 −5 | ok, 153 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 166 transits folded at one period: T0 2455689.22497 ± 0.00148, P 8.2563243 ± 0.0000288 d, 38.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.541 +0.055 −0.046 g/cm³, every a/R★ from it): Rp/R★ 0.00763 +0.00062 −0.00059, i 85.75 +0.19 −0.16°, b 0.928 +0.013 −0.026, a/R★ 12.49 +0.41 −0.37.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 521.7 m/s, mass < 5.798 M Jup (95%), e held.

![Kepler-381 d folded, Kepler](figures/Kepler-381_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-381 b, Kepler-381 c, Kepler-381 d subtracted; 189,903 points over 1875.85 d, white noise 1159 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.19843 d | 668.4 | 3.54 | 6.677 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 65.24624 d | 710 | 3.25 | 6.277 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 96.34689 d | 604.8 | 2.99 | 5.71 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 83.40807 d | 460 | 4.96 | 5.709 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 87.37988 d | 400.1 | 4.21 | 5.469 | 3 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-381 b, Kepler-381 c, Kepler-381 d subtracted; 677,426 points over 1470.43 d, white noise 39.65 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.60779 d | 378.2 | 0.6 | 31.6 | 5 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 71.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.0σ; odd/even depths differ by 25.5σ (630 and 10 ppm): an eclipsing binary at 169.2156 d?) |
| 92.0136 d | 304.4 | 0.882 | 30.92 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 69.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.7σ; odd/even depths differ by 26.2σ (574 and 47 ppm): an eclipsing binary at 184.0272 d?) |
| 78.21112 d | 294 | 0.849 | 30.18 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 70.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.6σ; odd/even depths differ by 21.5σ (46 and 473 ppm): an eclipsing binary at 156.4222 d?) |
| 67.72206 d | 252.2 | 0.677 | 27.49 | 7 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 21, 72.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.5σ; odd/even depths differ by 21.7σ (439 and 38 ppm): an eclipsing binary at 135.4441 d?) |
| 65.37982 d | 222.7 | 0.867 | 26.44 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 22, 73.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 23.1σ (22 and 409 ppm): an eclipsing binary at 130.7596 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-381 b, Kepler-381 c, Kepler-381 d subtracted; 867,682 points over 5605.67 d, white noise 159.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.68. Listed: 59.03992 d (352.1 ppm, SNR 34.79, 11 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.03992 d | 352.1 | 0.532 | 34.79 | 11 | candidate (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 769.2; odd/even depths differ by 15.1σ; odd/even depths differ by 15.5σ (166 and 478 ppm): an eclipsing binary at 118.0798 d?) |
| 92.01593 d | 347.1 | 0.68 | 32.05 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 72.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.4σ; odd/even depths differ by 28.4σ (648 and 32 ppm): an eclipsing binary at 184.0319 d?) |
| 84.60887 d | 291.4 | 0.857 | 31.69 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 71.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.1σ; odd/even depths differ by 26.1σ (489 and 9 ppm): an eclipsing binary at 169.2177 d?) |
| 85.72082 d | 264.9 | 0.861 | 29.96 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 73.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.5σ; odd/even depths differ by 27.8σ (520 and 27 ppm): an eclipsing binary at 171.4416 d?) |
| 67.72389 d | 209.4 | 0.877 | 27.61 | 10 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 76.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.3σ; odd/even depths differ by 23.4σ (384 and 24 ppm): an eclipsing binary at 135.4478 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

