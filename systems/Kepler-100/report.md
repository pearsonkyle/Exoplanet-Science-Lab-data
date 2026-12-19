# Kepler-100

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159654016 | 9 | 30 min, 2 min | 149,969 | 2458683 to 2460559 |
| Kepler | kplr006521045 | 46 | 29 min, 59 s | 1,787,464 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.321 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-100 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 30.7) | — | 0.00765 +0.00030 −0.00030 | 87.62 +0.78 −0.55 | 0.431 +0.084 −0.134 | 10.36 +0.40 −0.40 | 4.639 +0.164 −0.139 | 58 +5 −5 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455689.31890 ± 0.00394, P 6.8870609 ± 0.0000639 d, 60.7 ppm in the fold.

Kepler fit: 47 of 185 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.425 +0.034 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.00706 +0.00119 −0.00120, i 86.19 +1.51 −0.88°, b 0.681 +0.150 −0.269, a/R★ 10.22 +0.26 −0.31.

**Transits and velocities in one fit** (45 velocities: HIRES · Marcy 2014, 45; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 3.418 m/s, mass < 0.03317 M Jup (95%), e 0.175 +0.301 −0.119 (consistent with zero: under 0.771 at 95%). The catalogue: K 1.25 m/s, 0.01261687 M Jup, e 0.13. Also fitted as velocity signals: Kepler-100 e (K 2.1 m/s), Kepler-100 c (K 0.9 m/s), Kepler-100 d (K 0.5 m/s).

![Kepler-100 b folded, Kepler](figures/Kepler-100_b_kepler_fold.svg)

## Kepler-100 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | folded (SNR 7.79) | — | 0.01554 +0.00096 −0.00094 | 89.21 +0.56 −0.67 | 0.213 +0.180 −0.149 | 15.38 +0.60 −0.52 | 6.247 +0.281 −0.340 | 241 +31 −28 | ok, 19 windows |
| Kepler | 98 | 95 | 6.27 | 0.01390 +0.00016 −0.00015 | 89.32 +0.46 −0.44 | 0.184 +0.112 −0.123 | 15.50 +0.24 −0.40 | 6.293 +0.029 −0.025 | 193 +4 −4 | ok, 24 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459620.94253 ± 0.0081, P 12.8158711 ± 0.000192 d, 232 ppm in the fold.

Kepler fit: 24 of 95 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 95 times over 4.0 yr; T0 2455686.453349 ± 0.000605, P 12.81591482 ± 2.1e-5 d; χ²ᵣ 2.488, scatter 11.53 min (median error 6.27 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1844 ± 3600 ms/yr (ΔBIC 3.902).

![O − C of Kepler-100 c](figures/Kepler-100_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.425 +0.034 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.01287 +0.00035 −0.00027, i 89.25 +0.49 −0.52°, b 0.201 +0.135 −0.130, a/R★ 15.46 +0.40 −0.46.

**Transits and velocities in one fit** (49 velocities: HIRES · Marcy 2014, 49; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.981 m/s, mass < 0.05364 M Jup (95%), e 0.469 +0.100 −0.197, ω 345.7 +13.1 −13.8°. The catalogue: K 1.02819 m/s, 0.02218167 M Jup, e 0.02. Also fitted as velocity signals: Kepler-100 e (K 2.6 m/s), Kepler-100 b (K 1.7 m/s), Kepler-100 d (K 0.8 m/s).

![Kepler-100 c folded, TESS](figures/Kepler-100_c_tess_fold.svg)

![Kepler-100 c folded, Kepler](figures/Kepler-100_c_kepler_fold.svg)

## Kepler-100 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 19.9) | — | 0.00940 +0.00041 −0.00040 | 88.56 +0.10 −0.11 | 0.770 +0.038 −0.036 | 30.65 +1.12 −1.17 | 5.783 +0.235 −0.371 | 88 +8 −7 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455693.64504 ± 0.00518, P 35.3332163 ± 0.000431 d, 74.7 ppm in the fold.

Kepler fit: 19 of 38 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.425 +0.034 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.00784 +0.00072 −0.00068, i 89.41 +0.40 −0.49°, b 0.312 +0.258 −0.212, a/R★ 30.39 +0.78 −0.91.

**Transits and velocities in one fit** (88 velocities: HIRES · Marcy 2014, 49; Gaia RVS, 39): the sets are too coarse for this planet: K < 2.642 m/s, mass < 0.04223 M Jup (95%), e held. The catalogue: K 0.32486 m/s, 0.00943901 M Jup, e 0.38.

![Kepler-100 d folded, Kepler](figures/Kepler-100_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-100 b, Kepler-100 c, Kepler-100 d subtracted; 149,394 points over 1875.82 d, white noise 1492 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.69983 d | 508.8 | 7.03 | 6.27 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 95.82299 d | 534 | 5.96 | 6.107 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 98.88892 d | 453.2 | 7.03 | 6.011 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 80.69324 d | 489.7 | 4.62 | 5.737 | 3 | candidate |
| 5.4911 d | 225.5 | 1.16 | 5.075 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-100 b, Kepler-100 c, Kepler-100 d subtracted; 1,780,247 points over 1470.43 d, white noise 209.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.51196 d | 127.1 | 0.822 | 9.407 | 17 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 17, 41.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 6.7σ (223 and 42 ppm): an eclipsing binary at 165.0239 d?) |
| 67.27879 d | 84.41 | 1.47 | 8.627 | 20 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 48.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.4σ (138 and 32 ppm): an eclipsing binary at 134.5576 d?) |
| 19.51999 d | 48.1 | 1.05 | 7.738 | 63 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 75, 38.0σ; another planet's transit or a gap's edge?)) |
| 65.04878 d | 61.01 | 2.44 | 7.707 | 20 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 32.7; odd/even depths differ by 6.7σ; odd/even depths differ by 6.9σ (8 and 118 ppm): an eclipsing binary at 130.0976 d?) |
| 19.84305 d | 32.65 | 1.94 | 6.736 | 62 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-100 b, Kepler-100 c, Kepler-100 d subtracted; 1,930,360 points over 5605.67 d, white noise 210.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.89767 d | 45.68 | 4.95 | 7.756 | 19 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 9.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (70 and 21 ppm): an eclipsing binary at 135.7953 d?) |
| 81.25435 d | 39.24 | 6.61 | 7.58 | 19 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 11.9; odd/even depths differ by 7.5σ; odd/even depths differ by 7.0σ (85 and 11 ppm): an eclipsing binary at 162.5087 d?) |
| 78.91268 d | 49.5 | 4.82 | 7.478 | 16 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 13, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (76 and 23 ppm): an eclipsing binary at 157.8254 d?) |
| 79.86896 d | 63.67 | 2.58 | 7.456 | 17 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 13, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (95 and 40 ppm): an eclipsing binary at 159.7379 d?) |
| 90.41513 d | 52.91 | 4.28 | 7.452 | 14 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 11, 10.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

