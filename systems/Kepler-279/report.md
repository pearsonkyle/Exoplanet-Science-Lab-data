# Kepler-279

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158428960 | 9 | 30 min, 10 min, 2 min | 97,405 | 2458683 to 2460559 |
| Kepler | kplr006677841 | 26 | 29 min, 59 s | 744,986 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 8.101 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-279 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | 55 | 21.5 | 0.01945 +0.00029 −0.00027 | 89.63 +0.25 −0.33 | 0.091 +0.079 −0.063 | 14.18 +0.25 −0.24 | 6.715 +0.105 −0.107 | 378 +11 −10 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**All missions on one line:** 55 times over 3.9 yr; T0 2455733.887926 ± 0.002950, P 12.30970311 ± 7.9e-5 d; χ²ᵣ 2.823, scatter 46.86 min (median error 21.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 12430 ± 13800 ms/yr (ΔBIC 1.726).

![O − C of Kepler-279 b](figures/Kepler-279_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.353 +0.021 −0.019 g/cm³, every a/R★ from it): Rp/R★ 0.01923 +0.00038 −0.00052, i 88.92 +0.44 −0.51°, b 0.266 +0.119 −0.106, a/R★ 14.15 +0.27 −0.26 (not converged: the uncertainties are approximate). Kepler-279 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-279 b and Kepler-279 c alone give stellar densities 3.4σ apart (0.356 and 0.516 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 b and Kepler-279 e alone give stellar densities 3.4σ apart (0.356 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 c and Kepler-279 e alone give stellar densities 5.4σ apart (0.516 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 d and Kepler-279 e alone give stellar densities 3.4σ apart (0.560 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 8263 m/s, mass < 106.1 M Jup (95%), e held.

![Kepler-279 b folded, Kepler](figures/Kepler-279_b_kepler_fold.svg)

## Kepler-279 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 27 | 15.2 | 0.02484 +0.00045 −0.00036 | 89.68 +0.22 −0.26 | 0.185 +0.136 −0.125 | 32.67 +0.75 −1.07 | 8.407 +0.112 −0.154 | 617 +23 −18 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 27 times over 3.9 yr; T0 2455770.285752 ± 0.010400, P 35.73478869 ± 7.7e-4 d; χ²ᵣ 27.65, scatter 74.97 min (median error 15.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -251000 ± 141000 ms/yr (ΔBIC -84.73).

![O − C of Kepler-279 c](figures/Kepler-279_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.353 +0.021 −0.019 g/cm³, every a/R★ from it): Rp/R★ 0.02525 +0.00037 −0.00042, i 89.12 +0.10 −0.10°, b 0.438 +0.054 −0.048, a/R★ 28.79 +0.55 −0.52 (not converged: the uncertainties are approximate). Kepler-279 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-279 b and Kepler-279 c alone give stellar densities 3.4σ apart (0.356 and 0.516 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 b and Kepler-279 e alone give stellar densities 3.4σ apart (0.356 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 c and Kepler-279 e alone give stellar densities 5.4σ apart (0.516 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 d and Kepler-279 e alone give stellar densities 3.4σ apart (0.560 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 7129 m/s, mass < 133.9 M Jup (95%), e held.

![Kepler-279 c folded, Kepler](figures/Kepler-279_c_kepler_fold.svg)

## Kepler-279 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.27) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 16 | 14.7 | 0.02562 +0.00050 −0.00053 | 89.23 +0.12 −0.10 | 0.596 +0.049 −0.065 | 44.42 +2.24 −2.23 | 7.811 +0.144 −0.122 | 656 +26 −27 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.27; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 16 times over 3.9 yr; T0 2455852.460057 ± 0.026800, P 54.41576332 ± 2.9e-3 d; χ²ᵣ 128.7, scatter 225.8 min (median error 14.7 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1130000 ± 542000 ms/yr (ΔBIC -555.4).

![O − C of Kepler-279 d](figures/Kepler-279_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.353 +0.021 −0.019 g/cm³, every a/R★ from it): Rp/R★ 0.02649 +0.00045 −0.00048, i 88.95 +0.04 −0.06°, b 0.702 +0.018 −0.023, a/R★ 38.11 +0.73 −0.69 (not converged: the uncertainties are approximate). Kepler-279 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-279 b and Kepler-279 c alone give stellar densities 3.4σ apart (0.356 and 0.516 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 b and Kepler-279 e alone give stellar densities 3.4σ apart (0.356 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 c and Kepler-279 e alone give stellar densities 5.4σ apart (0.516 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 d and Kepler-279 e alone give stellar densities 3.4σ apart (0.560 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 11080 m/s, mass < 269.2 M Jup (95%), e held.

![Kepler-279 d folded, Kepler](figures/Kepler-279_d_kepler_fold.svg)

## Kepler-279 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 8 | 39.9 | 0.06052 +0.00133 −0.00068 | 88.90 +0.03 −0.03 | 0.982 +0.003 −0.002 | 51.02 +1.61 −1.21 | 5.928 +0.186 −0.197 | 3663 +162 −82 | ok, not converged, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 4 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

Kepler fit: rprs sits at the edge of its prior.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 8 times over 3.2 yr; T0 2455936.740054 ± 0.523000, P 98.52170271 ± 1.2e-1 d; χ²ᵣ 3932, scatter 1941 min (median error 39.9 min). Flags: excess scatter.

Period change (not significant): 23760000 ± 31300000 ms/yr (ΔBIC -2257).

![O − C of Kepler-279 e](figures/Kepler-279_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.353 +0.021 −0.019 g/cm³, every a/R★ from it): Rp/R★ 0.06113 +0.00219 −0.00127, i 89.00 +0.02 −0.01°, b 0.983 +0.005 −0.005, a/R★ 56.61 +1.08 −1.02 (not converged: the uncertainties are approximate). Kepler-279 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-279 b and Kepler-279 c alone give stellar densities 3.4σ apart (0.356 and 0.516 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 b and Kepler-279 e alone give stellar densities 3.4σ apart (0.356 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 c and Kepler-279 e alone give stellar densities 5.4σ apart (0.516 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-279 d and Kepler-279 e alone give stellar densities 3.4σ apart (0.560 and 0.259 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 3473 m/s, mass < 82.4 M Jup (95%), e held.

![Kepler-279 e folded, Kepler](figures/Kepler-279_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-279 b, Kepler-279 c, Kepler-279 d, Kepler-279 e subtracted; 96,483 points over 1875.28 d, white noise 7256 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.59663 d | 6159 | 5.41 | 7.979 | 2 | residue (single event: one transit carries 66% of the SNR²) |
| 87.53076 d | 5445 | 3.28 | 7.262 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 64.37586 d | 5024 | 3.84 | 7.066 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 80.62686 d | 5897 | 3.43 | 6.842 | 2 | unstable (single event: one transit carries 72% of the SNR²) |
| 75.25174 d | 5882 | 3.43 | 6.821 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-279 b, Kepler-279 c, Kepler-279 d, Kepler-279 e subtracted; 731,611 points over 1459.46 d, white noise 153.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.992268 d | 30.75 | 10 | 5.887 | 557 | alias (inconsistent depths: χ²/dof 1.4) |
| 5.976923 d | 49.15 | 10.1 | 5.477 | 190 | alias (inconsistent depths: χ²/dof 1.5) |
| 2.076745 d | 37.3 | 5.56 | 5.468 | 529 | alias |
| 5.118957 d | 46.12 | 9.35 | 5.313 | 218 | alias (inconsistent depths: χ²/dof 1.4) |
| 2.942015 d | 36.62 | 8.26 | 5.22 | 378 | alias (one transit deviates (epoch 387, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-279 b, Kepler-279 c, Kepler-279 d, Kepler-279 e subtracted; 821,883 points over 5591.77 d, white noise 715.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.76248 d | 256.6 | 6.28 | 6.682 | 17 | candidate |
| 25.05582 d | 101.2 | 12.6 | 6.47 | 52 | candidate |
| 1.992455 d | 36.37 | 6.45 | 6.154 | 665 | alias (inconsistent depths: χ²/dof 1.2) |
| 5.976774 d | 50.85 | 9.23 | 5.86 | 224 | alias (inconsistent depths: χ²/dof 1.4) |
| 2.942252 d | 41.84 | 6.44 | 5.815 | 450 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

