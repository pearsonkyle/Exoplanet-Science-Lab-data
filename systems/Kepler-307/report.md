# Kepler-307

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169930145 | 4 | 2 min | 74,074 | 2460313 to 2460559 |
| Kepler | kplr005299459 | 27 | 29 min, 59 s | 680,366 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 15.52 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 13.85 d in 2 of 10 seasons, rms beyond its errors 0 mmag (an upper bound). Rotation period: **13.85 d** (ZTF r).

## Kepler-307 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 124 | 108 | 8.13 | 0.02907 +0.00047 −0.00045 | 88.04 +0.16 −0.15 | 0.708 +0.027 −0.035 | 20.76 +0.84 −0.73 | 2.860 +0.051 −0.035 | 845 +27 −26 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 40 windows (the model integrates over the longer exposure).

**All missions on one line:** 108 times over 4.0 yr; T0 2455788.474477 ± 0.000652, P 10.41572887 ± 1.5e-5 d; χ²ᵣ 1.709, scatter 11.06 min (median error 8.13 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -5267 ± 2670 ms/yr (ΔBIC -1.947).

![O − C of Kepler-307 b](figures/Kepler-307_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.585 +0.196 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02970 +0.00049 −0.00051, i 88.01 +0.15 −0.14°, b 0.725 +0.025 −0.031, a/R★ 20.87 +0.83 −0.77.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 22980 m/s, mass < 280 M Jup (95%), e held.

![Kepler-307 b folded, Kepler](figures/Kepler-307_b_kepler_fold.svg)

## Kepler-307 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 47.7) | — | 0.02514 +0.00045 −0.00045 | 88.37 +0.13 −0.14 | 0.695 +0.030 −0.032 | 24.42 +0.90 −0.95 | 3.089 +0.052 −0.051 | 632 +23 −22 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455698.34756 ± 0.00264, P 13.0842091 ± 0.000082 d, 553 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.585 +0.196 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02499 +0.00052 −0.00055, i 88.32 +0.14 −0.13°, b 0.712 +0.029 −0.035, a/R★ 24.30 +0.96 −0.90.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 24220 m/s, mass < 323.9 M Jup (95%), e held.

![Kepler-307 c folded, Kepler](figures/Kepler-307_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-307 b, Kepler-307 c subtracted; 73,746 points over 246.345 d, white noise 15160 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5237009 d | 992.2 | 4.8 | 9.227 | 202 | candidate |
| 1.571124 d | 1344 | 4.52 | 6.823 | 66 | alias |
| 1.05015 d | 967 | 4.81 | 6.39 | 101 | alias |
| 2.625548 d | 2295 | 2.14 | 5.986 | 39 | alias |
| 6.367636 d | 6058 | 0.554 | 5.526 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-307 b, Kepler-307 c subtracted; 678,271 points over 1459.46 d, white noise 236.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.75968 d | 398.6 | 2.48 | 10.89 | 12 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 39.9; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (601 and 303 ppm): an eclipsing binary at 199.5194 d?) |
| 67.33167 d | 288.3 | 2.87 | 9.832 | 16 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (429 and 136 ppm): an eclipsing binary at 134.6633 d?) |
| 85.74122 d | 287.3 | 2.9 | 9.037 | 14 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 21.3) |
| 87.77431 d | 299 | 2.58 | 8.879 | 14 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 26.0) |
| 78.61162 d | 233.7 | 2.81 | 8.206 | 17 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 13, 14.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-307 b, Kepler-307 c subtracted; 752,236 points over 5594.7 d, white noise 251 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.75928 d | 402.2 | 2.48 | 11.05 | 12 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 40.4; odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (611 and 305 ppm): an eclipsing binary at 199.5186 d?) |
| 67.33189 d | 287.2 | 2.87 | 9.816 | 18 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 18.4; odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (430 and 130 ppm): an eclipsing binary at 134.6638 d?) |
| 86.78327 d | 306 | 2.37 | 8.211 | 15 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 12, 15.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.1σ (127 and 506 ppm): an eclipsing binary at 173.5665 d?) |
| 9.20129 d | 83.99 | 2.52 | 7.874 | 148 | candidate (inconsistent depths: χ²/dof 1.6) |
| 11.23063 d | 85.32 | 2.69 | 7.52 | 121 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 93, 16.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

