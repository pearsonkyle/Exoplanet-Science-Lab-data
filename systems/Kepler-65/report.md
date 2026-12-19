# Kepler-65

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121731834 | 10 | 2 min | 181,732 | 2458683 to 2460559 |
| Kepler | kplr005866724 | 46 | 29 min, 59 s | 1,787,487 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 1.408 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-65 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 117 | not recovered (fold SNR 6.37) | — | — | — | — | — | — | — | not run |
| Kepler | 586 | folded (SNR 69.7) | — | 0.00892 +0.00022 −0.00021 | 88.18 +1.24 −1.52 | 0.167 +0.133 −0.114 | 5.21 +0.15 −0.14 | 3.135 +0.089 −0.062 | 80 +4 −4 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 639 transits folded at one period: T0 2455688.39365 ± 0.00267, P 2.1549094 ± 0.0000136 d, 86.4 ppm in the fold.

Kepler fit: 65 of 585 windows fitted (one in 9), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.611 +0.055 −0.056 g/cm³, every a/R★ from it): Rp/R★ 0.00932 +0.00056 −0.00058, i 87.41 +1.65 −1.78°, b 0.241 +0.159 −0.153, a/R★ 5.31 +0.15 −0.17.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 441.2 m/s, mass < 3.232 M Jup (95%), e held. The catalogue: K 1.04781 m/s, 0.0076 M Jup, e 0.028.

![Kepler-65 b folded, Kepler](figures/Kepler-65_b_kepler_fold.svg)

## Kepler-65 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 11.1) | — | 0.01668 +0.00073 −0.00075 | 88.46 +1.06 −0.83 | 0.277 +0.140 −0.188 | 10.31 +0.35 −0.33 | 4.220 +0.179 −0.173 | 278 +25 −24 | ok, 45 windows |
| Kepler | 218 | 216 | 2.37 | 0.01687 +0.00014 −0.00014 | 87.61 +0.57 −0.42 | 0.430 +0.058 −0.089 | 10.34 +0.42 −0.35 | 3.999 +0.011 −0.012 | 285 +5 −5 | ok, 44 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459623.69274 ± 0.00405, P 5.8599882 ± 0.0000438 d, 261 ppm in the fold.

Kepler fit: 44 of 216 windows fitted (one in 5), to keep the fit under 60000 points.

**All missions on one line:** 216 times over 4.0 yr; T0 2455744.412140 ± 0.000130, P 5.85993895 ± 2.0e-6 d; χ²ᵣ 1.535, scatter 3.334 min (median error 2.37 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -254.1 ± 345 ms/yr (ΔBIC 4.543).

![O − C of Kepler-65 c](figures/Kepler-65_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.611 +0.055 −0.056 g/cm³, every a/R★ from it): Rp/R★ 0.01719 +0.00024 −0.00027, i 87.55 +0.40 −0.39°, b 0.443 +0.055 −0.060, a/R★ 10.35 +0.30 −0.33.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 385.4 m/s, mass < 3.951 M Jup (95%), e held. The catalogue: K 1.52403 m/s, 0.017 M Jup, e 0.02.

![Kepler-65 c folded, TESS](figures/Kepler-65_c_tess_fold.svg)

![Kepler-65 c folded, Kepler](figures/Kepler-65_c_kepler_fold.svg)

## Kepler-65 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | 132 | 11.3 | 0.01036 +0.00019 −0.00017 | 87.61 +0.37 −0.32 | 0.534 +0.052 −0.067 | 12.82 +0.50 −0.47 | 4.158 +0.073 −0.058 | 107 +4 −4 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler fit: 33 of 132 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 132 times over 3.9 yr; T0 2455710.933861 ± 0.000941, P 8.13125043 ± 1.9e-5 d; χ²ᵣ 2.802, scatter 19.89 min (median error 11.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 896.1 ± 3480 ms/yr (ΔBIC 4.698).

![O − C of Kepler-65 d](figures/Kepler-65_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.611 +0.055 −0.056 g/cm³, every a/R★ from it): Rp/R★ 0.00990 +0.00036 −0.00038, i 87.80 +0.34 −0.34°, b 0.494 +0.061 −0.070, a/R★ 12.88 +0.37 −0.41.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 572.5 m/s, mass < 6.614 M Jup (95%), e held. The catalogue: K 1.16488 m/s, 0.013 M Jup, e 0.014.

![Kepler-65 d folded, Kepler](figures/Kepler-65_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-65 b, Kepler-65 c, Kepler-65 d subtracted; 180,980 points over 1875.85 d, white noise 1452 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.98901 d | 634.6 | 4.32 | 7.547 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 69.06482 d | 730.7 | 4.32 | 7.149 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 62.96097 d | 583.6 | 6.51 | 6.934 | 3 | candidate (single event: one transit carries 80% of the SNR²; odd/even depths differ by 3.3σ (979 and 388 ppm): an eclipsing binary at 125.9219 d?) |
| 97.33791 d | 980.8 | 2.2 | 6.755 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 80.09618 d | 517.3 | 5.09 | 6.733 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 22, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-65 b, Kepler-65 c, Kepler-65 d subtracted; 1,781,108 points over 1470.43 d, white noise 192.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.01. Listed: 85.57764 d (157.2 ppm, SNR 12.24, 13 transits); 55.81197 d (92.46 ppm, SNR 9.636, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.57764 d | 157.2 | 0.828 | 12.24 | 13 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 187.5; odd/even depths differ by 7.9σ; odd/even depths differ by 8.1σ (281 and 70 ppm): an eclipsing binary at 171.1553 d?) |
| 55.81197 d | 92.46 | 0.872 | 9.636 | 22 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 110.7; odd/even depths differ by 7.3σ; odd/even depths differ by 7.1σ (31 and 167 ppm): an eclipsing binary at 111.6239 d?) |
| 8.130869 d | 14.26 | 6.92 | 8.89 | 153 | residue (inconsistent depths: χ²/dof 2.3) |
| 38.7216 d | 50.24 | 1.71 | 8.14 | 33 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 37, 37.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.3σ (75 and 34 ppm): an eclipsing binary at 77.4432 d?) |
| 35.15365 d | 38.29 | 3.06 | 8.124 | 35 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 41, 31.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-65 b, Kepler-65 c, Kepler-65 d subtracted; 1,963,041 points over 5605.67 d, white noise 193.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Listed: 58.3808 d (352.7 ppm, SNR 27.8, 24 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.57959 d | 386.5 | 0.828 | 32.33 | 14 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 826.7; odd/even depths differ by 30.8σ; odd/even depths differ by 31.0σ (816 and 69 ppm): an eclipsing binary at 171.1592 d?) |
| 58.3808 d | 352.7 | 0.51 | 27.8 | 24 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 111.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.4σ; odd/even depths differ by 21.0σ (576 and 34 ppm): an eclipsing binary at 116.7616 d?) |
| 55.81358 d | 319.6 | 0.503 | 26.76 | 27 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 505.6; odd/even depths differ by 27.0σ; odd/even depths differ by 25.8σ (34 and 650 ppm): an eclipsing binary at 111.6272 d?) |
| 47.23439 d | 269.8 | 0.577 | 25.59 | 30 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 436.4; odd/even depths differ by 21.0σ; odd/even depths differ by 21.1σ (472 and 26 ppm): an eclipsing binary at 94.4688 d?) |
| 37.20739 d | 255.7 | 0.476 | 23.17 | 36 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 39, 112.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.7σ; odd/even depths differ by 20.5σ (469 and 21 ppm): an eclipsing binary at 74.4148 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

