# Kepler-80

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184296619 | 5 | 2 min | 91,649 | 2459420 to 2460559 |
| Kepler | kplr004852528 | 31 | 29 min, 59 s | 1,027,873 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 22.71 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.031 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-80 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |
| Kepler | 154 | 136 | 6.39 | 0.03658 +0.00058 −0.00054 | 88.46 +0.22 −0.23 | 0.528 +0.057 −0.055 | 19.56 +0.81 −0.70 | 2.457 +0.025 −0.028 | 1338 +43 −39 | ok, not converged, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

Kepler fit: 68 of 136 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 136 times over 4.0 yr; T0 2455700.719203 ± 0.000616, P 7.05352874 ± 1.1e-5 d; χ²ᵣ 2.854, scatter 11.25 min (median error 6.39 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 193.15 d, half-amplitude 8.528 ± 0.759 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.2e-9.

![O − C of Kepler-80 b](figures/Kepler-80_b_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.03686 +0.00114 −0.00141, i 88.56 +0.30 −0.25°, b 0.494 +0.070 −0.094, a/R★ 19.61 +0.74 −0.60 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 58870 m/s, mass < 685.2 M Jup (95%), e held.

![Kepler-80 b folded, Kepler](figures/Kepler-80_b_kepler_fold.svg)

## Kepler-80 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.28) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | 108 | 5.97 | 0.03808 +0.00075 −0.00054 | 88.34 +0.16 −0.10 | 0.680 +0.021 −0.041 | 23.29 +0.94 −0.65 | 2.454 +0.021 −0.031 | 1450 +58 −41 | ok, not converged, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.28; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 69 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 108 times over 3.9 yr; T0 2455715.086074 ± 0.000686, P 9.52162917 ± 1.6e-5 d; χ²ᵣ 3.165, scatter 10.78 min (median error 5.97 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 193.66 d, half-amplitude 8.679 ± 0.824 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.22e-7.

![O − C of Kepler-80 c](figures/Kepler-80_c_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.03657 +0.00083 −0.00091, i 88.45 +0.15 −0.14°, b 0.647 +0.039 −0.047, a/R★ 23.95 +0.90 −0.74 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 52940 m/s, mass < 707.6 M Jup (95%), e held.

![Kepler-80 c folded, Kepler](figures/Kepler-80_c_kepler_fold.svg)

## Kepler-80 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 353 | folded (SNR 30.9) | — | 0.01978 +0.00060 −0.00063 | 88.89 +0.72 −0.77 | 0.217 +0.145 −0.140 | 11.23 +0.33 −0.37 | 2.072 +0.056 −0.058 | 391 +24 −25 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 385 transits folded at one period: T0 2455695.12970 ± 0.0017, P 3.0721359 ± 0.0000124 d, 389 ppm in the fold.

Kepler fit: 117 of 351 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.02030 +0.00294 −0.00299, i 86.29 +1.01 −0.52°, b 0.731 +0.094 −0.198, a/R★ 11.27 +0.42 −0.35 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 77700 m/s, mass < 685.3 M Jup (95%), e held.

![Kepler-80 d folded, Kepler](figures/Kepler-80_d_kepler_fold.svg)

## Kepler-80 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 26.6) | — | 0.02024 +0.00102 −0.00087 | 88.05 +0.45 −0.47 | 0.509 +0.108 −0.111 | 14.84 +0.62 −0.53 | 2.117 +0.112 −0.156 | 410 +42 −35 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455692.26806 ± 0.00162, P 4.6453660 ± 0.0000179 d, 416 ppm in the fold.

Kepler fit: 118 of 235 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.02223 +0.00276 −0.00271, i 87.35 +0.74 −0.49°, b 0.686 +0.123 −0.186, a/R★ 14.84 +0.56 −0.46 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 51880 m/s, mass < 478.9 M Jup (95%), e held.

![Kepler-80 e folded, Kepler](figures/Kepler-80_e_kepler_fold.svg)

## Kepler-80 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 131 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 1088 | folded (SNR 30.8) | — | 0.01580 +0.00069 −0.00067 | 87.03 +1.90 −1.62 | 0.277 +0.137 −0.177 | 5.28 +0.16 −0.18 | 1.400 +0.048 −0.050 | 250 +22 −21 | ok, 217 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1181 transits folded at one period: T0 2455694.41866 ± 0.00121, P 0.9867858 ± 0.00000283 d, 251 ppm in the fold.

Kepler fit: 217 of 1085 windows fitted (one in 5), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.01825 +0.00210 −0.00223, i 85.23 +2.80 −2.24°, b 0.443 +0.200 −0.258, a/R★ 5.28 +0.20 −0.16 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the amplitude is not measured: K < 63290 m/s, mass < 311.8 M Jup (95%), e held.

![Kepler-80 f folded, Kepler](figures/Kepler-80_f_kepler_fold.svg)

## Kepler-80 g

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 7.15) | — | 0.01633 +0.00162 −0.00156 | 88.43 +0.10 −0.09 | 0.872 +0.027 −0.032 | 31.86 +1.17 −1.15 | 1.830 +0.179 −0.144 | 267 +55 −48 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 83 transits folded at one period: T0 2455687.89290 ± 0.00253, P 14.6455030 ± 0.0000881 d, 202 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 6 planets of the star in one fit** (Kepler; one stellar density, 2.866 +0.335 −0.256 g/cm³, every a/R★ from it): Rp/R★ 0.01374 +0.00558 −0.00390, i 88.84 +0.77 −2.03°, b 0.647 +1.115 −0.425, a/R★ 31.91 +1.20 −0.98 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 52500 m/s, mass < 848.4 M Jup (95%), e held.

![Kepler-80 g folded, Kepler](figures/Kepler-80_g_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-80 b, Kepler-80 c, Kepler-80 d, Kepler-80 e, Kepler-80 f, Kepler-80 g subtracted; 91,351 points over 1139.21 d, white noise 24890 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.538646 d | 5148 | 0.467 | 6.088 | 86 | alias |
| 69.38947 d | 10750 | 2.38 | 5.724 | 3 | candidate |
| 84.7655 d | 10750 | 2.38 | 5.72 | 3 | untested |
| 2.016684 d | 5912 | 0.388 | 5.459 | 63 | alias |
| 14.89062 d | 9202 | 1.09 | 5.39 | 9 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-80 b, Kepler-80 c, Kepler-80 d, Kepler-80 e, Kepler-80 f, Kepler-80 g subtracted; 1,025,054 points over 1459.46 d, white noise 1605 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Listed: 94.73451 d (1117 ppm, SNR 11.54, 9 transits); 93.21808 d (871.5 ppm, SNR 10.87, 11 transits); 73.9429 d (910.6 ppm, SNR 10.83, 11 transits); 79.68942 d (678.3 ppm, SNR 9.755, 14 transits); 61.36977 d (704.3 ppm, SNR 9.346, 11 transits); 42.07134 d (547.3 ppm, SNR 8.78, 14 transits); 32.31728 d (454.3 ppm, SNR 8.599, 24 transits); 23.96091 d (395 ppm, SNR 8.55, 32 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.73451 d | 1117 | 1.11 | 11.54 | 9 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 19.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (1314 and 494 ppm): an eclipsing binary at 189.4690 d?) |
| 93.21808 d | 871.5 | 1.51 | 10.87 | 11 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 20.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (1146 and 308 ppm): an eclipsing binary at 186.4362 d?) |
| 73.9429 d | 910.6 | 1.22 | 10.83 | 11 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 20.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (1603 and 286 ppm): an eclipsing binary at 147.8858 d?) |
| 79.68942 d | 678.3 | 1.47 | 9.755 | 14 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 20.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.4σ (344 and 962 ppm): an eclipsing binary at 159.3788 d?) |
| 58.57469 d | 649.6 | 1.23 | 9.487 | 14 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 24, 21.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 5.7σ (253 and 1035 ppm): an eclipsing binary at 117.1494 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-80 b, Kepler-80 c, Kepler-80 d, Kepler-80 e, Kepler-80 f, Kepler-80 g subtracted; 1,116,884 points over 5594.7 d, white noise 1697 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.24745 d | 1225 | 0.853 | 10.81 | 9 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 19.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.5σ (1403 and 140 ppm): an eclipsing binary at 188.4949 d?) |
| 88.56754 d | 835.9 | 0.907 | 9.167 | 10 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 16, 20.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 3.9σ (471 and 1225 ppm): an eclipsing binary at 177.1351 d?) |
| 79.70514 d | 614.4 | 1.36 | 9.08 | 16 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 18, 18.9σ; another planet's transit or a gap's edge?)) |
| 82.94548 d | 823.7 | 0.887 | 8.286 | 8 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 17, 21.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 7.3σ (1554 and 167 ppm): an eclipsing binary at 165.8910 d?) |
| 56.22656 d | 612 | 0.804 | 7.192 | 13 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 25, 22.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.1σ (1045 and 27 ppm): an eclipsing binary at 112.4531 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

