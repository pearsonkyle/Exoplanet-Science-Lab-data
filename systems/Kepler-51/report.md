# Kepler-51

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27846348 | 9 | 2 min | 154,288 | 2458683 to 2460584 |
| Kepler | kplr011773022 | 27 | 29 min, 59 s | 680,364 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 23.16 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.136 mmag (an upper bound). ZTF r: 10.43 d in 2 of 11 seasons (not reliable), rms beyond its errors 2.01 mmag (an upper bound).

## Kepler-51 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 5.73) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | 28 | 2.37 | 0.07252 +0.00044 −0.00040 | 89.88 +0.09 −0.11 | 0.124 +0.111 −0.090 | 61.60 +0.52 −1.19 | 5.774 +0.026 −0.025 | 5260 +63 −58 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.73; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**All missions on one line:** 28 times over 3.7 yr; T0 2455759.745774 ± 0.000668, P 45.15529952 ± 7.1e-5 d; χ²ᵣ 6.822, scatter 5.486 min (median error 2.37 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 808.19 d, half-amplitude 7.029 ± 0.637 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000813.

![O − C of Kepler-51 b](figures/Kepler-51_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.407 +0.034 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.07244 +0.00032 −0.00028, i 89.91 +0.05 −0.06°, b 0.101 +0.070 −0.059, a/R★ 63.78 +0.30 −0.54. Kepler-51 c: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-51 b folded, Kepler](figures/Kepler-51_b_kepler_fold.svg)

## Kepler-51 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | folded (SNR 22) | — | 0.05541 +0.01578 −0.00740 | 89.42 +0.04 −0.04 | 0.967 +0.026 −0.014 | 96.33 +5.11 −4.98 | 2.839 +0.124 −0.110 | 3070 +1998 −765 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455725.53177 ± 0.00158, P 85.3165415 ± 0.000319 d, 1420 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.407 +0.034 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.05128 +0.00584 −0.00372, i 89.43 +0.01 −0.01°, b 0.962 +0.011 −0.008, a/R★ 97.47 +0.46 −0.83. Kepler-51 c: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-51 c folded, Kepler](figures/Kepler-51_c_kepler_fold.svg)

## Kepler-51 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 2 | 34.1 | 0.10403 +0.00518 −0.00511 | 89.94 +0.04 −0.06 | 0.118 +0.124 −0.082 | 113.76 +7.15 −6.03 | 9.574 +0.506 −0.606 | 10822 +1104 −1037 | ok, 2 windows |
| Kepler | 10 | 10 | 1.93 | 0.09909 +0.00070 −0.00058 | 89.93 +0.05 −0.05 | 0.161 +0.099 −0.104 | 128.40 +1.39 −2.63 | 8.438 +0.043 −0.037 | 9820 +139 −114 | ok, 10 windows |

TESS fit: rprs sits at the edge of its prior.

**All missions on one line:** 12 times over 15.0 yr; T0 2455826.097471 ± 0.002530, P 130.17738735 ± 7.8e-4 d; χ²ᵣ 46.71, scatter 67.53 min (median error 2.17 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -74730 ± 42100 ms/yr (ΔBIC -144.4).

![O − C of Kepler-51 d](figures/Kepler-51_d_oc.svg)

**Kepler and TESS in one fit** (Kepler 10 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09914 +0.00073 −0.00062, i 89.93 +0.05 −0.05°, P 130.17745428 d (+1.2e-4 −1.2e-4), converged. Each mission alone: Kepler 0.0990942 ± 0.000637, TESS 0.104028 ± 0.00514 (0.95σ apart).

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.407 +0.034 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.09876 +0.00042 −0.00038, i 89.97 +0.02 −0.04°, b 0.076 +0.081 −0.052, a/R★ 129.18 +0.61 −1.10. Kepler-51 c: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

**Long baseline:** 12 times over 14.97 yr (Kepler 10, TESS 2): dP/dt -74730 ± 36800 ms/yr (ΔBIC -1.644). No flag.

![All published times of Kepler-51 d](figures/Kepler-51_d_baseline.svg)

![Kepler-51 d folded, TESS](figures/Kepler-51_d_tess_fold.svg)

![Kepler-51 d folded, Kepler](figures/Kepler-51_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-51 b, Kepler-51 c, Kepler-51 d subtracted; 153,522 points over 1900.98 d, white noise 20990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9088406 d | 1078 | 6.35 | 9.074 | 246 | threshold (secondary eclipse at phase 0.533, 80% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 1.362931 d | 1051 | 7.86 | 8.811 | 165 | candidate |
| 9.540563 d | 2390 | 6.47 | 6.644 | 25 | candidate |
| 3.633557 d | 1654 | 5.57 | 6.277 | 63 | alias |
| 2.272803 d | 1429 | 4.75 | 6.019 | 100 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-51 b, Kepler-51 c, Kepler-51 d subtracted; 678,387 points over 1459.46 d, white noise 325.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.174624 d | 61.31 | 20.6 | 9.547 | 157 | alias (one transit deviates (epoch 49, -5.6σ; another planet's transit or a gap's edge?)) |
| 93.01404 d | 422.9 | 3.87 | 8.904 | 13 | threshold (inconsistent depths: χ²/dof 14.2) |
| 8.081427 d | 61.15 | 14.3 | 8.057 | 159 | alias (inconsistent depths: χ²/dof 2.6) |
| 86.80827 d | 201.8 | 14.5 | 7.761 | 13 | residue (inconsistent depths: χ²/dof 12.9) |
| 98.17587 d | 286.4 | 7.3 | 7.618 | 14 | alias (inconsistent depths: χ²/dof 7.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-51 b, Kepler-51 c, Kepler-51 d subtracted; 832,272 points over 5619.82 d, white noise 1573 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.98988 d | 445.6 | 3.08 | 9.016 | 16 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 17.9) |
| 93.01168 d | 414.1 | 3.83 | 8.983 | 15 | residue (inconsistent depths: χ²/dof 13.9) |
| 97.40526 d | 506 | 1.94 | 7.99 | 13 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 13, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (895 and 204 ppm): an eclipsing binary at 194.8105 d?) |
| 65.8589 d | 311.7 | 3.32 | 7.81 | 23 | threshold (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 20, 9.4σ; another planet's transit or a gap's edge?)) |
| 49.08151 d | 220.2 | 5.31 | 7.525 | 32 | alias (inconsistent depths: χ²/dof 5.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

