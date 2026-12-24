# KOI-94

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273231214 | 9 | 2 min | 163,273 | 2458683 to 2460559 |
| Kepler | kplr006462863 | 24 | 29 min, 59 s | 876,947 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 4.108 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.024 mmag (an upper bound).

## KOI-94 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 171 | folded (SNR 36.5) | — | 0.01010 +0.00031 −0.00031 | 89.08 +0.65 −0.89 | 0.127 +0.116 −0.089 | 7.80 +0.16 −0.19 | 3.662 +0.080 −0.067 | 102 +6 −6 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 183 transits folded at one period: T0 2455694.53720 ± 0.0032, P 3.7431806 ± 0.0000284 d, 111 ppm in the fold.

Kepler fit: 43 of 171 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.662 +0.014 −0.018 g/cm³, every a/R★ from it): Rp/R★ 0.01079 +0.00089 −0.00087, i 88.21 +1.20 −1.34°, b 0.247 +0.184 −0.166, a/R★ 7.89 +0.05 −0.07 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 1340 m/s, mass < 11.98 M Jup (95%), e held. The catalogue: K 3.3 m/s, 0.033 M Jup, e 0.25.

![KOI-94 b folded, Kepler](figures/KOI-94_b_kepler_fold.svg)

## KOI-94 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 6.71) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | 60 | 2.23 | 0.02585 +0.00014 −0.00012 | 89.44 +0.37 −0.44 | 0.153 +0.113 −0.099 | 15.54 +0.16 −0.37 | 5.203 +0.011 −0.011 | 668 +7 −6 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.71; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 57 windows (the model integrates over the longer exposure).

**All missions on one line:** 60 times over 4.0 yr; T0 2455731.937424 ± 0.000507, P 10.42367956 ± 1.3e-5 d; χ²ᵣ 7.558, scatter 7.378 min (median error 2.23 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 155.12 d, half-amplitude 6.896 ± 0.377 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.01e-16.

![O − C of KOI-94 c](figures/KOI-94_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.662 +0.014 −0.018 g/cm³, every a/R★ from it): Rp/R★ 0.02576 +0.00019 −0.00017, i 89.57 +0.26 −0.27°, b 0.118 +0.071 −0.071, a/R★ 15.61 +0.11 −0.15 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 587.6 m/s, mass < 5.83 M Jup (95%), e held. The catalogue: K 3.5 m/s, 0.049 M Jup, e 0.43.

![KOI-94 c folded, Kepler](figures/KOI-94_c_kepler_fold.svg)

## KOI-94 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 5.04 | 0.07173 +0.00117 −0.00113 | 89.42 +0.35 −0.29 | 0.268 +0.119 −0.160 | 26.56 +0.76 −1.02 | 6.669 +0.078 −0.079 | 5145 +170 −161 | ok, 9 windows |
| Kepler | 31 | 31 | 0.394 | 0.06980 +0.00013 −0.00015 | 89.30 +0.05 −0.05 | 0.318 +0.020 −0.023 | 26.07 +0.18 −0.18 | 6.691 +0.007 −0.006 | 4873 +18 −22 | ok, 31 windows |

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 15.3 yr; T0 2455703.059739 ± 0.000113, P 22.34297212 ± 5.4e-6 d; χ²ᵣ 4.789, scatter 1.513 min (median error 0.475 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 43.27 ± 207 ms/yr (ΔBIC 3.48).

![O − C of KOI-94 d](figures/KOI-94_d_oc.svg)

**Kepler and TESS in one fit** (Kepler 31 transits, TESS 9 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.06984 +0.00013 −0.00014, i 89.29 +0.05 −0.05°, P 22.342973926 d (+2.6e-6 −2.4e-6), converged. Each mission alone: Kepler 0.0698033 ± 0.000141, TESS 0.0717306 ± 0.00115 (1.66σ apart).

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.662 +0.014 −0.018 g/cm³, every a/R★ from it): Rp/R★ 0.06982 +0.00017 −0.00015, i 89.27 +0.05 −0.06°, b 0.332 +0.025 −0.019, a/R★ 25.95 +0.18 −0.24 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 2276 m/s, mass < 37.42 M Jup (95%), e held. The catalogue: K 18.3 m/s, 0.334 M Jup, e 0.022.

**Long baseline:** 40 times over 15.29 yr (Kepler 31, TESS 9): dP/dt 43.27 ± 210 ms/yr (ΔBIC 3.646). No flag.

![All published times of KOI-94 d](figures/KOI-94_d_baseline.svg)

![KOI-94 d folded, TESS](figures/KOI-94_d_tess_fold.svg)

![KOI-94 d folded, Kepler](figures/KOI-94_d_kepler_fold.svg)

## KOI-94 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 3 | 18.8 | 0.04810 +0.00162 −0.00159 | 89.84 +0.11 −0.16 | 0.128 +0.130 −0.090 | 46.38 +1.15 −1.18 | 9.262 +0.209 −0.238 | 2314 +158 −151 | ok, 3 windows |
| Kepler | 12 | 12 | 1.45 | 0.04147 +0.00027 −0.00035 | 89.53 +0.13 −0.08 | 0.385 +0.057 −0.099 | 47.28 +1.71 −1.29 | 8.498 +0.024 −0.026 | 1720 +22 −29 | ok, 12 windows |

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 15.2 yr; T0 2455809.040592 ± 0.001480, P 54.31998959 ± 1.7e-4 d; χ²ᵣ 29.61, scatter 27.24 min (median error 1.58 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2606 ± 7190 ms/yr (ΔBIC -1.187).

![O − C of KOI-94 e](figures/KOI-94_e_oc.svg)

**Kepler and TESS in one fit** (Kepler 12 transits, TESS 3 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04143 +0.00031 −0.00038, i 89.55 +0.15 −0.10°, P 54.32000934 d (+2.8e-5 −2.9e-5), converged. Each mission alone: Kepler 0.041469 ± 0.000309, TESS 0.0481038 ± 0.00161 (4.05σ apart). The missions' own fits give Rp/R★ 4.05σ apart (Kepler 0.04147, TESS 0.04810): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.662 +0.014 −0.018 g/cm³, every a/R★ from it): Rp/R★ 0.04179 +0.00013 −0.00013, i 89.50 +0.02 −0.03°, b 0.405 +0.020 −0.016, a/R★ 46.91 +0.32 −0.44 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 1933 m/s, mass < 42.77 M Jup (95%), e held. The catalogue: K 4.5 m/s, 0.11 M Jup, e 0.019.

**Long baseline:** 15 times over 15.17 yr (Kepler 12, TESS 3): dP/dt -2606 ± 7440 ms/yr (ΔBIC 2.585). No flag.

![All published times of KOI-94 e](figures/KOI-94_e_baseline.svg)

![KOI-94 e folded, TESS](figures/KOI-94_e_tess_fold.svg)

![KOI-94 e folded, Kepler](figures/KOI-94_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-94 b, KOI-94 c, KOI-94 d, KOI-94 e subtracted; 162,722 points over 1875.85 d, white noise 3758 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.06. Listed: 93.60155 d (21230 ppm, SNR 18.73, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.60155 d | 21230 | 1.34 | 18.73 | 2 | threshold (single event: one transit carries 98% of the SNR²; odd/even depths differ by 9.5σ (21517 and 6678 ppm): an eclipsing binary at 187.2031 d?; odd/even transits offset by 47.3 min (11.4σ): an eccentric eclipsing binary at 187.2031 d?) |
| 83.74875 d | 21020 | 1.34 | 18.68 | 2 | alias (single event: one transit carries 98% of the SNR²; odd/even depths differ by 9.6σ (21517 and 6636 ppm): an eclipsing binary at 167.4975 d?; odd/even transits offset by 47.2 min (11.4σ): an eccentric eclipsing binary at 167.4975 d?) |
| 86.30769 d | 8979 | 1.34 | 13.14 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 10.8σ; another planet's transit or a gap's edge?)) |
| 66.30307 d | 6470 | 1.34 | 12.81 | 3 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 117.3; odd/even depths differ by 11.4σ; odd/even depths differ by 10.9σ (919 and 11910 ppm): an eclipsing binary at 132.6061 d?) |
| 69.18581 d | 6381 | 1.34 | 12.75 | 3 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 120.1; odd/even depths differ by 14.5σ; odd/even depths differ by 14.4σ (21517 and 3075 ppm): an eclipsing binary at 138.3716 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-94 b, KOI-94 c, KOI-94 d, KOI-94 e subtracted; 873,702 points over 1459.46 d, white noise 373.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.12002 d | 125.8 | 4.76 | 10.44 | 7 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 17.6) |
| 39.6348 d | 153.8 | 0.833 | 8.865 | 16 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 36, 26.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 4.9σ (69 and 240 ppm): an eclipsing binary at 79.2696 d?) |
| 54.36556 d | 66.93 | 6.74 | 8.441 | 12 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 17.9) |
| 75.31491 d | 144.6 | 1.73 | 8.13 | 9 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 19, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (233 and 50 ppm): an eclipsing binary at 150.6298 d?) |
| 59.13876 d | 63.69 | 6.94 | 7.481 | 10 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 17.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-94 b, KOI-94 c, KOI-94 d, KOI-94 e subtracted; 1,036,807 points over 5594.7 d, white noise 383.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.11919 d | 128.4 | 4.76 | 10.55 | 9 | candidate (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 14.0) |
| 60.63111 d | 222.8 | 0.857 | 10.24 | 14 | residue (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 78.5; odd/even depths differ by 6.9σ; odd/even depths differ by 5.7σ (28 and 306 ppm): an eclipsing binary at 121.2622 d?) |
| 96.83431 d | 158.2 | 3.13 | 9.858 | 9 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 18.1) |
| 97.8741 d | 106.8 | 6.14 | 9.77 | 9 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 25.7) |
| 95.56411 d | 104.8 | 6.66 | 9.308 | 8 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 6, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (34 and 181 ppm): an eclipsing binary at 191.1282 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
