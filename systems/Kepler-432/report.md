# Kepler-432

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26817004 | 9 | 30 min, 2 min | 124,581 | 2458683 to 2460559 |
| Kepler | kplr010864656 | 31 | 29 min, 59 s | 948,448 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.466 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.276 mmag (an upper bound).

## Kepler-432 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 2 | 35 | 0.03501 +0.00162 −0.00149 | 88.85 +0.77 −1.11 | 0.161 +0.151 −0.107 | 15.73 +0.58 −0.54 | 15.175 +0.643 −0.631 | 1225 +116 −102 | ok, 2 windows |
| Kepler | 21 | 20 | 7.05 | 0.02771 +0.00023 −0.00021 | 89.02 +0.64 −0.96 | 0.138 +0.129 −0.090 | 16.08 +0.14 −0.41 | 14.940 +0.064 −0.056 | 768 +13 −11 | ok, 20 windows |

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**All missions on one line:** 22 times over 14.7 yr; T0 2455897.035090 ± 0.001130, P 52.50087119 ± 1.3e-4 d; χ²ᵣ 1.649, scatter 13.64 min (median error 7.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1516 ± 4300 ms/yr (ΔBIC 2.886).

![O − C of Kepler-432 b](figures/Kepler-432_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 20 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.02780 +0.00022 −0.00021, i 88.84 +0.85 −0.88°, P 52.500853513 d (+9.1e-5 −8.8e-5), converged. Each mission alone: Kepler 0.0277054 ± 0.000218, TESS 0.0350063 ± 0.00156 (4.65σ apart). The missions' own fits give Rp/R★ 4.65σ apart (Kepler 0.02771, TESS 0.03501): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 881.6 m/s, mass < 16.96 M Jup (95%), e held. The catalogue: K 286.8 m/s, 5.41 M Jup, e 0.5134.

**Long baseline:** 22 times over 14.66 yr (Kepler 20, TESS 2): dP/dt 1516 ± 4400 ms/yr (ΔBIC 2.972). No flag.

![All published times of Kepler-432 b](figures/Kepler-432_b_baseline.svg)

![Kepler-432 b folded, TESS](figures/Kepler-432_b_tess_fold.svg)

![Kepler-432 b folded, Kepler](figures/Kepler-432_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-432 b subtracted; 123,985 points over 1875.84 d, white noise 2465 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.76895 d | 1767 | 3.28 | 7.196 | 2 | unstable (single event: one transit carries 63% of the SNR²) |
| 10.96617 d | 446.9 | 3.46 | 6.401 | 21 | candidate (one transit deviates (epoch 3, 3.5σ; another planet's transit or a gap's edge?)) |
| 74.70057 d | 1103 | 3.97 | 6.184 | 3 | unstable (single event: one transit carries 69% of the SNR²) |
| 54.83534 d | 681 | 7.09 | 5.969 | 4 | residue |
| 84.53802 d | 999.3 | 4.68 | 5.916 | 3 | unstable (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-432 b subtracted; 944,733 points over 1470.43 d, white noise 340.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.060234 d | 56.45 | 3.4 | 5.715 | 150 | candidate |
| 9.731147 d | 36.38 | 9.58 | 5.672 | 125 | candidate |
| 11.13182 d | 54.13 | 5.02 | 5.637 | 107 | candidate |
| 1.194795 d | 21.15 | 3.42 | 5.585 | 1006 | candidate |
| 15.59212 d | 39.68 | 11.2 | 5.368 | 80 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-432 b subtracted; 1,069,144 points over 5605.67 d, white noise 344.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.060254 d | 57.41 | 3.39 | 10.34 | 176 | candidate (inconsistent depths: χ²/dof 2.2) |
| 16.73611 d | 74.74 | 3.97 | 9.68 | 86 | candidate (inconsistent depths: χ²/dof 2.1) |
| 11.13142 d | 52.71 | 5.02 | 9.6 | 127 | candidate (inconsistent depths: χ²/dof 2.0) |
| 15.59206 d | 39.41 | 11.2 | 9.415 | 91 | candidate (inconsistent depths: χ²/dof 2.7) |
| 8.391415 d | 36.7 | 6.87 | 9.155 | 169 | alias (inconsistent depths: χ²/dof 2.5) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

