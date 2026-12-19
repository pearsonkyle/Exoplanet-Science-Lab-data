# Kepler-10

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377780790 | 13 | 2 min, 30 min | 179,575 | 2458683 to 2460559 |
| Kepler | kplr011904151 | 35 | 29 min, 59 s | 1,427,735 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 13 sectors; 5-95 % range 1.304 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 342 | folded (SNR 14.7) | — | 0.01305 +0.00066 −0.00072 | 83.81 +3.26 −2.06 | 0.368 +0.105 −0.194 | 3.38 +0.11 −0.11 | 1.815 +0.074 −0.052 | 170 +18 −18 | ok, 171 windows |
| Kepler | 1179 | 1029 | 4.82 | 0.01270 +0.00023 −0.00020 | 83.95 +2.10 −1.65 | 0.359 +0.083 −0.117 | 3.40 +0.12 −0.11 | 1.812 +0.021 −0.016 | 161 +6 −5 | ok, 86 windows |

TESS: too shallow to time transit by transit; all 414 transits folded at one period: T0 2459621.02342 ± 0.00153, P 0.8374910 ± 0.00000237 d, 174 ppm in the fold.

TESS fit: 171 of 342 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: 86 of 1029 windows fitted (one in 12), to keep the fit under 60000 points.

**All missions on one line:** 1029 times over 4.0 yr; T0 2455690.679545 ± 0.000120, P 0.83749103 ± 2.6e-7 d; χ²ᵣ 1.622, scatter 8.283 min (median error 4.82 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -7.86 ± 47.8 ms/yr (ΔBIC 6.892).

![O − C of Kepler-10 b](figures/Kepler-10_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.095 +0.135 −0.116 g/cm³, every a/R★ from it): Rp/R★ 0.01299 +0.00032 −0.00032, i 84.14 +2.71 −1.92°, b 0.350 +0.099 −0.154, a/R★ 3.44 +0.14 −0.13.

**Transits and velocities in one fit** (454 velocities: HIRES · Weiss 2024, 81; HARPN HARPN · DRS 0.3.7, 9; HARPN HARPN · DRS 3.3.12, 229; HARPN · Dumusque 2014, 135; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): K 3.02 +0.25 −0.23 m/s, mass 0.0131 +0.0010 −0.0010 M Jup (4.2 M⊕), e 0.122 +0.047 −0.048, ω 144.8 +19.7 −32.1°. The catalogue: K 2.32 m/s, 0.01019418 M Jup, e 0. Also fitted as velocity signals: Kepler-10 c (K 2.2 m/s), Kepler-10 d (K 1.7 m/s).

![Kepler-10 b folded, TESS](figures/Kepler-10_b_tess_fold.svg)

![Kepler-10 b folded, Kepler](figures/Kepler-10_b_kepler_fold.svg)

## Kepler-10 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 6.61) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 24 | 2.25 | 0.02061 +0.00018 −0.00016 | 89.47 +0.08 −0.07 | 0.472 +0.048 −0.055 | 48.34 +1.50 −1.46 | 6.883 +0.023 −0.022 | 425 +8 −7 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.61; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 24 times over 3.7 yr; T0 2455696.386550 ± 0.000430, P 45.29431561 ± 4.8e-5 d; χ²ᵣ 1.811, scatter 3.123 min (median error 2.25 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1191 ± 8710 ms/yr (ΔBIC 3.144).

![O − C of Kepler-10 c](figures/Kepler-10_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.095 +0.135 −0.116 g/cm³, every a/R★ from it): Rp/R★ 0.02038 +0.00024 −0.00025, i 89.63 +0.19 −0.13°, b 0.314 +0.093 −0.159, a/R★ 49.15 +1.95 −1.79.

**Transits and velocities in one fit** (500 velocities: HIRES · Weiss 2024, 88; HARPN HARPN · DRS 0.3.7, 10; HARPN HARPN · DRS 3.3.12, 256; HARPN · Dumusque 2014, 146; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): K 2.34 +0.23 −0.22 m/s, mass 0.0387 +0.0036 −0.0036 M Jup (12.3 M⊕), e 0.032 +0.033 −0.024 (consistent with zero: under 0.0873 at 95%). The catalogue: K 2.19 m/s, 0.03552231 M Jup, e 0.136. Also fitted as velocity signals: Kepler-10 b (K 2.8 m/s), Kepler-10 d (K 1.8 m/s).

![Kepler-10 c folded, Kepler](figures/Kepler-10_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-10 b, Kepler-10 c subtracted; 178,648 points over 1875.85 d, white noise 1283 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.34921 d | 370 | 6.54 | 7.066 | 4 | alias |
| 83.42402 d | 412.8 | 6.05 | 6.493 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 74.09594 d | 374.6 | 10.8 | 6.419 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.44535 d | 497.4 | 4.29 | 6.35 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 72.73624 d | 391.2 | 6.06 | 6.309 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-10 b, Kepler-10 c subtracted; 1,423,580 points over 1470.43 d, white noise 217.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8374893 d | 16.27 | 2.99 | 20.64 | 1180 | residue (inconsistent depths: χ²/dof 2.3) |
| 1.674977 d | 14.97 | 4.05 | 15.51 | 586 | residue (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.487, 88% of the transit's depth (SNR 13.7): a companion that bright is a star (eclipsing binary)) |
| 2.512452 d | 16.48 | 3.95 | 13.77 | 393 | residue (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.338, 84% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |
| 87.47504 d | 67.05 | 5.91 | 12.14 | 11 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 50.6; odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (104 and 23 ppm): an eclipsing binary at 174.9501 d?) |
| 3.350001 d | 17.36 | 3.52 | 11.92 | 294 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.504, 82% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-10 b, Kepler-10 c subtracted; 1,602,228 points over 5605.67 d, white noise 227 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.837491 d | 16.07 | 3 | 22.53 | 1525 | residue (inconsistent depths: χ²/dof 2.4; odd/even transits offset by 61.5 min (25.7σ): an eccentric eclipsing binary at 1.6750 d?) |
| 1.674975 d | 14.87 | 4.05 | 16.84 | 759 | residue (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.487, 87% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 2.512451 d | 16.43 | 3.95 | 14.99 | 511 | residue (inconsistent depths: χ²/dof 2.1; secondary eclipse at phase 0.338, 83% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 87.4694 d | 64.34 | 6.41 | 13.38 | 16 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 41.8; odd/even depths differ by 8.1σ; odd/even depths differ by 8.0σ (100 and 22 ppm): an eclipsing binary at 174.9388 d?) |
| 3.350005 d | 17.23 | 3.52 | 12.97 | 381 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.504, 82% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

