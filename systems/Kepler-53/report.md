# Kepler-53

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122446315 | 3 | 2 min | 54,085 | 2460313 to 2460559 |
| Kepler | kplr005358241 | 25 | 29 min, 59 s | 687,604 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 37.88 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 3 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-53 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 33.7) | — | 0.02780 +0.00065 −0.00073 | 88.66 +0.28 −0.22 | 0.627 +0.062 −0.092 | 26.76 +1.95 −1.60 | 4.345 +0.130 −0.136 | 773 +36 −40 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455697.79527 ± 0.00368, P 18.6491967 ± 0.000163 d, 693 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 23 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.148 +0.240 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.02765 +0.00088 −0.00092, i 88.90 +0.31 −0.24°, b 0.531 +0.083 −0.124, a/R★ 27.64 +1.81 −1.70.

**Velocities:** no velocities.

![Kepler-53 b folded, Kepler](figures/Kepler-53_b_kepler_fold.svg)

## Kepler-53 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 20 | 17.9 | 0.03235 +0.00089 −0.00083 | 89.18 +0.14 −0.14 | 0.633 +0.058 −0.075 | 44.00 +2.88 −2.81 | 5.465 +0.115 −0.112 | 1046 +59 −53 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.7 yr; T0 2455729.448272 ± 0.004510, P 38.55795815 ± 4.6e-4 d; χ²ᵣ 3.509, scatter 24.36 min (median error 17.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -119400 ± 71900 ms/yr (ΔBIC -6.691).

![O − C of Kepler-53 c](figures/Kepler-53_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.148 +0.240 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.03202 +0.00081 −0.00086, i 89.22 +0.15 −0.13°, b 0.611 +0.059 −0.084, a/R★ 44.85 +2.93 −2.76.

**Velocities:** no velocities.

![Kepler-53 c folded, Kepler](figures/Kepler-53_c_kepler_fold.svg)

## Kepler-53 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.58) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 19.1) | — | 0.01705 +0.00084 −0.00083 | 88.56 +0.69 −0.52 | 0.446 +0.128 −0.204 | 17.63 +1.10 −1.06 | 3.846 +0.198 −0.201 | 291 +29 −28 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455693.43334 ± 0.00333, P 9.7519704 ± 0.0000771 d, 297 ppm in the fold.

Kepler fit: 56 of 111 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.148 +0.240 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.01568 +0.00181 −0.00196, i 88.46 +0.82 −0.64°, b 0.485 +0.173 −0.249, a/R★ 17.94 +1.17 −1.10.

**Velocities:** no velocities.

![Kepler-53 d folded, Kepler](figures/Kepler-53_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-53 b, Kepler-53 c, Kepler-53 d subtracted; 53,817 points over 246.344 d, white noise 36210 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.664076 d | 4826 | 3.27 | 5.696 | 27 | candidate |
| 1.824313 d | 7708 | 0.85 | 5.637 | 41 | candidate |
| 6.098368 d | 9267 | 1.75 | 5.249 | 12 | candidate |
| 0.863606 d | 7109 | 0.381 | 5.17 | 90 | candidate |
| 0.5330208 d | 2912 | 1.45 | 5.161 | 139 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-53 b, Kepler-53 c, Kepler-53 d subtracted; 685,655 points over 1459.46 d, white noise 452.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17759 d | 743.5 | 0.906 | 8.487 | 6 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 17.5) |
| 97.08251 d | 662 | 0.995 | 7.486 | 6 | threshold (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 9, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.3σ (947 and 356 ppm): an eclipsing binary at 194.1650 d?) |
| 30.11702 d | 272.2 | 1.38 | 6.123 | 34 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 29, 7.7σ; another planet's transit or a gap's edge?)) |
| 1.644706 d | 100.4 | 0.532 | 5.937 | 276 | alias |
| 1.459491 d | 74.04 | 0.855 | 5.874 | 309 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-53 b, Kepler-53 c, Kepler-53 d subtracted; 739,828 points over 5594.69 d, white noise 1235 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17455 d | 484.2 | 1.8 | 7.661 | 15 | candidate (one transit deviates (epoch 10, 5.1σ; another planet's transit or a gap's edge?)) |
| 65.62691 d | 418.1 | 1.78 | 7.036 | 16 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 13, 7.6σ; another planet's transit or a gap's edge?)) |
| 92.36144 d | 463.7 | 1.7 | 6.509 | 11 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 9, 5.5σ; another planet's transit or a gap's edge?)) |
| 68.22768 d | 392.6 | 1.53 | 6.164 | 17 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 12, 7.9σ; another planet's transit or a gap's edge?)) |
| 64.89141 d | 238.3 | 2.49 | 4.766 | 18 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

