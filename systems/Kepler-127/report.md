# Kepler-127

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164881786 | 11 | 30 min, 2 min | 152,444 | 2458683 to 2460559 |
| Kepler | kplr009451706 | 32 | 29 min, 59 s | 1,026,217 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.878 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-127 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 21.3) | — | 0.01035 +0.00030 −0.00028 | 87.68 +0.12 −0.13 | 0.794 +0.018 −0.020 | 19.59 +0.62 −0.65 | 3.517 +0.084 −0.081 | 107 +6 −6 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455681.87170 ± 0.00297, P 14.4359153 ± 0.000101 d, 87.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.693 +0.045 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01071 +0.00065 −0.00065, i 87.74 +0.13 −0.13°, b 0.777 +0.026 −0.035, a/R★ 19.69 +0.42 −0.61.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 578 m/s, mass < 7.087 M Jup (95%), e held.

![Kepler-127 b folded, Kepler](figures/Kepler-127_b_kepler_fold.svg)

## Kepler-127 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 40 | 6.09 | 0.01662 +0.00016 −0.00015 | 89.55 +0.26 −0.22 | 0.246 +0.108 −0.143 | 31.57 +0.78 −1.11 | 7.015 +0.033 −0.030 | 276 +5 −5 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 4.0 yr; T0 2455747.505305 ± 0.001270, P 29.39337445 ± 1.0e-4 d; χ²ᵣ 4.947, scatter 16.93 min (median error 6.09 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 32870 ± 13500 ms/yr (ΔBIC -25.48).

![O − C of Kepler-127 c](figures/Kepler-127_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.693 +0.045 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01590 +0.00028 −0.00029, i 89.62 +0.24 −0.23°, b 0.211 +0.119 −0.131, a/R★ 31.63 +0.68 −0.99.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 854 m/s, mass < 15.14 M Jup (95%), e held.

![Kepler-127 c folded, Kepler](figures/Kepler-127_c_kepler_fold.svg)

## Kepler-127 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 19 | 4.76 | 0.01782 +0.00018 −0.00017 | 89.22 +0.08 −0.07 | 0.592 +0.032 −0.042 | 43.74 +1.55 −1.39 | 7.034 +0.052 −0.046 | 318 +6 −6 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 19 times over 3.3 yr; T0 2455686.372736 ± 0.000948, P 48.63022992 ± 1.6e-4 d; χ²ᵣ 2.262, scatter 9.8 min (median error 4.76 min). No flag.

No period stands out in the O − C.

Period change (not significant): -63350 ± 33100 ms/yr (ΔBIC -5.323).

![O − C of Kepler-127 d](figures/Kepler-127_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.693 +0.045 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01759 +0.00024 −0.00026, i 89.26 +0.05 −0.07°, b 0.570 +0.036 −0.031, a/R★ 44.25 +0.95 −1.38.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 712.8 m/s, mass < 15.08 M Jup (95%), e held.

![Kepler-127 d folded, Kepler](figures/Kepler-127_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-127 b, Kepler-127 c, Kepler-127 d subtracted; 151,799 points over 1875.82 d, white noise 1804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6045823 d | 201.9 | 1.98 | 12.96 | 426 | threshold (secondary eclipse at phase 0.341, 95% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 1.007638 d | 219.4 | 2.32 | 12.04 | 258 | threshold (secondary eclipse at phase 0.400, 81% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 0.8061064 d | 195.7 | 2.17 | 11.6 | 323 | threshold (secondary eclipse at phase 0.505, 101% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 1.410674 d | 255.4 | 2.04 | 10.91 | 183 | threshold (secondary eclipse at phase 0.150, 76% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 1.209154 d | 228.1 | 2.1 | 10.78 | 218 | threshold (secondary eclipse at phase 0.326, 91% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-127 b, Kepler-127 c, Kepler-127 d subtracted; 1,022,971 points over 1470.43 d, white noise 237.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Listed: 67.19757 d (189.9 ppm, SNR 16.05, 14 transits); 92.49756 d (129.3 ppm, SNR 15.52, 10 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.19757 d | 189.9 | 1.92 | 16.05 | 14 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 132.6; odd/even depths differ by 16.9σ; odd/even depths differ by 17.0σ (404 and 3 ppm): an eclipsing binary at 134.3951 d?) |
| 92.49756 d | 129.3 | 6.64 | 15.52 | 10 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 185.0; odd/even depths differ by 9.0σ; odd/even depths differ by 8.8σ (212 and 64 ppm): an eclipsing binary at 184.9951 d?) |
| 44.79671 d | 143.8 | 1.43 | 13.51 | 21 | unstable (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 92.1) |
| 57.81692 d | 89.66 | 5.68 | 12.97 | 17 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 120.0; odd/even depths differ by 8.6σ; odd/even depths differ by 8.6σ (28 and 147 ppm): an eclipsing binary at 115.6338 d?) |
| 33.59889 d | 96.47 | 1.83 | 11.5 | 29 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 68.6; odd/even depths differ by 11.2σ; odd/even depths differ by 10.4σ (195 and 20 ppm): an eclipsing binary at 67.1978 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-127 b, Kepler-127 c, Kepler-127 d subtracted; 1,174,838 points over 5605.67 d, white noise 241.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.78508 d | 101.4 | 2.95 | 13.98 | 28 | unstable (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 90.4; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (122 and 78 ppm): an eclipsing binary at 89.5702 d?) |
| 57.81518 d | 87.25 | 5.68 | 13.97 | 23 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 98.9; odd/even depths differ by 9.3σ; odd/even depths differ by 9.3σ (27 and 143 ppm): an eclipsing binary at 115.6304 d?) |
| 60.61095 d | 82.05 | 5.31 | 12.55 | 21 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 47.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 8.9σ (23 and 140 ppm): an eclipsing binary at 121.2219 d?) |
| 56.33528 d | 82.11 | 4.77 | 12.17 | 23 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 112.4; odd/even depths differ by 7.8σ; odd/even depths differ by 7.7σ (136 and 31 ppm): an eclipsing binary at 112.6706 d?) |
| 59.66526 d | 72.21 | 4.51 | 11.12 | 23 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, 45.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.1σ (23 and 115 ppm): an eclipsing binary at 119.3305 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

