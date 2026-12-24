# Kepler-158

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120103325 | 7 | 2 min | 124,058 | 2459391 to 2460533 |
| Kepler | kplr004633570 | 25 | 29 min, 59 s | 844,727 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 12.96 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.451 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-158 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 31.4) | — | 0.02857 +0.00056 −0.00057 | 88.86 +0.08 −0.07 | 0.726 +0.024 −0.028 | 36.61 +1.30 −1.22 | 2.540 +0.044 −0.042 | 816 +32 −32 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455676.12264 ± 0.00221, P 16.7091761 ± 0.0000898 d, 648 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.427 +0.385 −0.338 g/cm³, every a/R★ from it): Rp/R★ 0.02830 +0.00071 −0.00074, i 88.90 +0.08 −0.08°, b 0.712 +0.029 −0.031, a/R★ 36.98 +1.34 −1.26.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 15450 m/s, mass < 171.4 M Jup (95%), e held.

![Kepler-158 b folded, Kepler](figures/Kepler-158_b_kepler_fold.svg)

## Kepler-158 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 25.9) | — | 0.02372 +0.00059 −0.00065 | 89.59 +0.14 −0.10 | 0.379 +0.081 −0.121 | 52.80 +1.82 −1.81 | 3.932 +0.077 −0.076 | 563 +28 −30 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455675.16273 ± 0.00348, P 28.5514663 ± 0.000242 d, 555 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.427 +0.385 −0.338 g/cm³, every a/R★ from it): Rp/R★ 0.02252 +0.00085 −0.00085, i 89.59 +0.17 −0.12°, b 0.375 +0.098 −0.140, a/R★ 52.86 +1.91 −1.80.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 11040 m/s, mass < 142.5 M Jup (95%), e held.

![Kepler-158 c folded, Kepler](figures/Kepler-158_c_kepler_fold.svg)

## Kepler-158 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 269 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 1330 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-158 b, Kepler-158 c, Kepler-158 d subtracted; 123,545 points over 1142.48 d, white noise 13410 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75575 d | 13470 | 1.9 | 7.595 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 98.55381 d | 12740 | 2.71 | 7.566 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 80.33794 d | 6323 | 3.75 | 7.194 | 3 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.2σ (12185 and 5024 ppm): an eclipsing binary at 160.6759 d?) |
| 82.64597 d | 13790 | 0.753 | 6.98 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.91847 d | 8581 | 2.11 | 6.843 | 2 | alias (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-158 b, Kepler-158 c, Kepler-158 d subtracted; 842,664 points over 1426.42 d, white noise 1363 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.91179 d | 636.9 | 1.5 | 10.08 | 11 | candidate (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 22.1; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (336 and 893 ppm): an eclipsing binary at 133.8236 d?) |
| 85.20142 d | 492.6 | 2.08 | 9.849 | 12 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 17.0; odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (781 and 304 ppm): an eclipsing binary at 170.4028 d?) |
| 81.18618 d | 623.1 | 1.2 | 8.556 | 9 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 8.0σ (1443 and 219 ppm): an eclipsing binary at 162.3724 d?) |
| 98.74349 d | 655.7 | 1.28 | 8.398 | 5 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 6.2σ (1196 and 223 ppm): an eclipsing binary at 197.4870 d?) |
| 44.73636 d | 403.9 | 1.08 | 7.711 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 21, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.1σ (615 and 182 ppm): an eclipsing binary at 89.4727 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-158 b, Kepler-158 c, Kepler-158 d subtracted; 966,553 points over 5568.62 d, white noise 1499 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.94325 d | 1089 | 1.26 | 11.29 | 4 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ (281 and 1321 ppm): an eclipsing binary at 185.8865 d?) |
| 81.89003 d | 566.8 | 1.54 | 10.49 | 14 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 11, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (1008 and 214 ppm): an eclipsing binary at 163.7801 d?) |
| 85.20084 d | 490.5 | 2.08 | 10.19 | 14 | candidate (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 15.9; odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (774 and 296 ppm): an eclipsing binary at 170.4017 d?) |
| 98.74133 d | 636.2 | 1.39 | 8.763 | 6 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 6.9σ (1185 and 150 ppm): an eclipsing binary at 197.4827 d?) |
| 53.03959 d | 484.7 | 1.13 | 8.295 | 14 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.0σ (220 and 803 ppm): an eclipsing binary at 106.0792 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

