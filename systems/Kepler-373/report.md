# Kepler-373

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299218776 | 5 | 2 min | 80,708 | 2460313 to 2460559 |
| Kepler | kplr012058204 | 27 | 29 min, 59 s | 680,364 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 13.14 ppt. ZTF g: 6.552 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 9.261 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-373 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 22.2) | — | 0.01581 +0.00059 −0.00059 | 85.30 +0.41 −0.36 | 0.784 +0.030 −0.033 | 9.59 +0.50 −0.40 | 2.854 +0.104 −0.115 | 250 +19 −18 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 245 transits folded at one period: T0 2455696.42463 ± 0.00242, P 5.5352891 ± 0.0000318 d, 201 ppm in the fold.

Kepler fit: 111 of 222 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.555 +0.075 −0.072 g/cm³, every a/R★ from it): Rp/R★ 0.01474 +0.00130 −0.00137, i 85.50 +0.74 −0.50°, b 0.759 +0.063 −0.105, a/R★ 9.65 +0.42 −0.43.

**Velocities:** no velocities.

![Kepler-373 b folded, Kepler](figures/Kepler-373_b_kepler_fold.svg)

## Kepler-373 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 10.2) | — | 0.01663 +0.00117 −0.00113 | 87.34 +0.14 −0.14 | 0.931 +0.012 −0.015 | 20.04 +0.94 −0.80 | 2.612 +0.179 −0.160 | 277 +40 −36 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455695.97881 ± 0.00222, P 16.7260896 ± 0.0000883 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.555 +0.075 −0.072 g/cm³, every a/R★ from it): Rp/R★ 0.01714 +0.00125 −0.00132, i 87.48 +0.15 −0.16°, b 0.888 +0.019 −0.023, a/R★ 20.18 +0.87 −0.91.

**Velocities:** no velocities.

![Kepler-373 c folded, Kepler](figures/Kepler-373_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-373 b, Kepler-373 c subtracted; 80,240 points over 246.343 d, white noise 13640 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.47945 d | 16520 | 0.412 | 7.835 | 4 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 10, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.4σ (6180 and 28785 ppm): an eclipsing binary at 42.9589 d?) |
| 12.89462 d | 11130 | 0.496 | 7.52 | 7 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 17, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.8σ (18395 and 4095 ppm): an eclipsing binary at 25.7892 d?) |
| 19.32236 d | 13070 | 0.431 | 7.009 | 5 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (24130 and 4644 ppm): an eclipsing binary at 38.6447 d?) |
| 5.157223 d | 4669 | 0.667 | 6.544 | 23 | unstable (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 44, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (2383 and 6705 ppm): an eclipsing binary at 10.3144 d?) |
| 16.28928 d | 9138 | 0.48 | 6.442 | 8 | unstable (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-373 b, Kepler-373 c subtracted; 678,511 points over 1459.46 d, white noise 323.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.354981 d | 69.24 | 0.838 | 5.427 | 129 | alias |
| 2.368015 d | 51.26 | 1.03 | 5.308 | 222 | alias |
| 0.7607823 d | 51.79 | 0.328 | 5.297 | 570 | alias |
| 28.59051 d | 132.7 | 1.71 | 5.234 | 45 | alias |
| 4.437897 d | 62.33 | 1.27 | 5.206 | 199 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-373 b, Kepler-373 c subtracted; 759,100 points over 5594.69 d, white noise 1386 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.52157 d | 418.1 | 0.899 | 6.533 | 5 | candidate |
| 13.43885 d | 148.3 | 0.719 | 5.316 | 41 | alias |
| 37.39255 d | 264.4 | 0.602 | 5.214 | 13 | alias |
| 44.83173 d | 137.4 | 2.34 | 4.863 | 30 | alias |
| 21.47408 d | 169.4 | 0.692 | 4.801 | 28 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

