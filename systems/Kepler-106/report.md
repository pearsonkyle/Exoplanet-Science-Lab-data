# Kepler-106

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184997417 | 9 | 30 min, 10 min, 2 min | 87,001 | 2458683 to 2460559 |
| Kepler | kplr008395660 | 46 | 29 min, 59 s | 1,787,487 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 4.746 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 2.961 mmag (an upper bound).

## Kepler-106 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.58) | — | — | — | — | — | — | — | not run |
| Kepler | 206 | folded (SNR 12.9) | — | 0.00684 +0.00067 −0.00061 | 88.49 +0.96 −1.10 | 0.359 +0.263 −0.226 | 13.64 +0.53 −0.48 | 3.213 +0.231 −0.480 | 47 +10 −8 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 224 transits folded at one period: T0 2455689.92910 ± 0.00283, P 6.1649388 ± 0.0000411 d, 46.6 ppm in the fold.

Kepler fit: 52 of 206 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.341 +0.133 −0.154 g/cm³, every a/R★ from it): Rp/R★ 0.00692 +0.00389 −0.00261, i 84.12 +2.77 −2.16°, b 1.411 +0.519 −0.665, a/R★ 13.91 +0.45 −0.55. Kepler-106 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51): the sets are too coarse for this planet: K < 1862 m/s, mass < 16.59 M Jup (95%), e held.

![Kepler-106 b folded, Kepler](figures/Kepler-106_b_kepler_fold.svg)

## Kepler-106 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 76.3) | — | 0.02226 +0.00031 −0.00029 | 88.24 +0.14 −0.13 | 0.717 +0.026 −0.029 | 23.27 +0.96 −0.87 | 3.246 +0.026 −0.025 | 496 +14 −13 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455688.53067 ± 0.00278, P 13.5707835 ± 0.0000888 d, 431 ppm in the fold.

Kepler fit: 48 of 96 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.341 +0.133 −0.154 g/cm³, every a/R★ from it): Rp/R★ 0.02150 +0.00054 −0.00064, i 88.34 +0.12 −0.15°, b 0.684 +0.033 −0.032, a/R★ 23.54 +0.76 −0.93. Kepler-106 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (52 velocities: Gaia RVS, 52): the sets are too coarse for this planet: K < 2390 m/s, mass < 28.88 M Jup (95%), e held. The catalogue: K 2.71 m/s, 0.033 M Jup, e 0.

![Kepler-106 c folded, Kepler](figures/Kepler-106_c_kepler_fold.svg)

## Kepler-106 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 11.2) | — | 0.00846 +0.00051 −0.00055 | 89.13 +0.19 −0.16 | 0.517 +0.074 −0.103 | 33.96 +1.41 −1.39 | 4.667 +0.188 −0.158 | 72 +9 −9 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455699.94395 ± 0.00431, P 23.9804278 ± 0.000243 d, 65.8 ppm in the fold.

Kepler fit: 28 of 55 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.341 +0.133 −0.154 g/cm³, every a/R★ from it): Rp/R★ 0.00813 +0.00194 −0.00194, i 88.81 +0.58 −0.32°, b 0.711 +0.174 −0.343, a/R★ 34.41 +1.11 −1.36. Kepler-106 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (52 velocities: Gaia RVS, 52): the sets are too coarse for this planet: K < 2077 m/s, mass < 30.06 M Jup (95%), e held.

![Kepler-106 d folded, Kepler](figures/Kepler-106_d_kepler_fold.svg)

## Kepler-106 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 29 | 5.87 | 0.02272 +0.00036 −0.00027 | 89.73 +0.16 −0.15 | 0.243 +0.117 −0.136 | 51.03 +1.22 −1.90 | 6.515 +0.044 −0.042 | 516 +16 −12 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

**All missions on one line:** 29 times over 3.8 yr; T0 2455642.601858 ± 0.000727, P 43.84444716 ± 8.1e-5 d; χ²ᵣ 1.116, scatter 6.85 min (median error 5.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10750 ± 13900 ms/yr (ΔBIC 2.701).

![O − C of Kepler-106 e](figures/Kepler-106_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.341 +0.133 −0.154 g/cm³, every a/R★ from it): Rp/R★ 0.02337 +0.00040 −0.00040, i 89.69 +0.17 −0.14°, b 0.276 +0.112 −0.149, a/R★ 51.45 +1.65 −2.04. Kepler-106 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (52 velocities: Gaia RVS, 52): the sets are too coarse for this planet: K < 2190 m/s, mass < 38.08 M Jup (95%), e held. The catalogue: K 1.95 m/s, 0.035 M Jup, e 0.

![Kepler-106 e folded, Kepler](figures/Kepler-106_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-106 b, Kepler-106 c, Kepler-106 d, Kepler-106 e subtracted; 86,571 points over 1875.84 d, white noise 2928 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.2058 d | 69880 | 0.409 | 23.87 | 0 | undersampled (0 transits with data) |
| 51.55464 d | 73650 | 0.488 | 23.86 | 0 | undersampled (0 transits with data) |
| 69.85204 d | 69890 | 0.441 | 23.77 | 0 |  (0 transits with data) |
| 96.76246 d | 37720 | 0.341 | 18.4 | 1 | undersampled (1 transit with data) |
| 93.4604 d | 27810 | 0.315 | 15.75 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-106 b, Kepler-106 c, Kepler-106 d, Kepler-106 e subtracted; 1,782,536 points over 1470.43 d, white noise 608 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.57354 d | 130.8 | 0.973 | 7.728 | 33 | unstable (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.1) |
| 62.39803 d | 70.14 | 4.93 | 7.688 | 21 | threshold (inconsistent depths: χ²/dof 18.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (105 and 44 ppm): an eclipsing binary at 124.7961 d?) |
| 74.36211 d | 89.03 | 3.66 | 7.599 | 17 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 12.5σ; another planet's transit or a gap's edge?)) |
| 95.75407 d | 90.68 | 3.72 | 7.477 | 15 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 14, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (49 and 129 ppm): an eclipsing binary at 191.5081 d?) |
| 78.04762 d | 74.97 | 4.76 | 7.413 | 17 | residue (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 16.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-106 b, Kepler-106 c, Kepler-106 d, Kepler-106 e subtracted; 1,870,101 points over 5605.67 d, white noise 614.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.36159 d | 81.52 | 2.95 | 6.858 | 26 | alias (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 3.8σ; odd/even depths differ by 4.2σ (137 and 37 ppm): an eclipsing binary at 124.7232 d?) |
| 50.17762 d | 55.05 | 4.64 | 6.557 | 31 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 26, 12.5σ; another planet's transit or a gap's edge?)) |
| 53.53918 d | 59.04 | 3.92 | 6.298 | 29 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 14.1σ; another planet's transit or a gap's edge?)) |
| 52.4775 d | 86.81 | 1.92 | 5.91 | 26 | candidate (inconsistent depths: χ²/dof 3.7) |
| 51.17558 d | 53.62 | 3.81 | 5.616 | 30 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 26, 14.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

