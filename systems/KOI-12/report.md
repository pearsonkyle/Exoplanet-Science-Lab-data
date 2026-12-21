# KOI-12

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169461816 | 7 | 2 min | 119,422 | 2458683 to 2460559 |
| Kepler | kplr005812701 | 48 | 59 s | 1,923,066 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.535 ppt. ZTF: none (south of its sky, or too bright).

## KOI-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 2.13 | 0.09107 +0.00060 −0.00058 | 89.11 +0.13 −0.13 | 0.425 +0.048 −0.052 | 23.00 +0.51 −0.60 | 7.499 +0.046 −0.038 | 8294 +110 −106 | ok, 9 windows |
| Kepler | 74 | 74 | 0.558 | 0.09020 +0.00011 −0.00012 | 89.23 +0.03 −0.02 | 0.375 +0.008 −0.012 | 23.60 +0.10 −0.08 | 7.451 +0.005 −0.005 | 8137 +19 −22 | ok, not converged, 74 windows |

Kepler fit: Short cadence binned to 300 s in 74 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 83 times over 15.3 yr; T0 2455711.660419 ± 0.000100, P 17.85522790 ± 3.1e-6 d; χ²ᵣ 6.143, scatter 1.377 min (median error 0.576 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1375.3 d, half-amplitude 1.022 ± 0.0859 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000189.

![O − C of KOI-12 b](figures/KOI-12_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 37 transits, TESS 9 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09015 +0.00013 −0.00015, i 89.24 +0.03 −0.03°, P 17.855227627 d (+1.4e-6 −1.4e-6), converged. Each mission alone: Kepler 0.0902032 ± 0.000114, TESS 0.0910732 ± 0.000591 (1.45σ apart).

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3906 m/s, mass < 66.28 M Jup (95%), e held. The catalogue: K 800 m/s, 1.1 M Jup, e 0.34.

**Long baseline:** 154 times over 15.3 yr (Kepler 74, literature 71, TESS 9): dP/dt 98.2 ± 91.1 ms/yr (ΔBIC 3.874). No flag.

![All published times of KOI-12 b](figures/KOI-12_b_baseline.svg)

![KOI-12 b folded, TESS](figures/KOI-12_b_tess_fold.svg)

![KOI-12 b folded, Kepler](figures/KOI-12_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-12 b subtracted; 118,937 points over 1875.85 d, white noise 1989 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.37. Listed: 0.5446302 d (740.5 ppm, SNR 14.82, 301 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5446302 d | 740.5 | 0.574 | 14.82 | 301 | threshold (secondary eclipse at phase 0.505, 92% of the transit's depth (SNR 13.8): a companion that bright is a star (eclipsing binary)) |
| 0.635402 d | 775.3 | 0.574 | 14.45 | 262 | threshold (secondary eclipse at phase 0.144, 92% of the transit's depth (SNR 13.3): a companion that bright is a star (eclipsing binary)) |
| 0.7261755 d | 617.3 | 0.801 | 12.63 | 227 | threshold (secondary eclipse at phase 0.498, 92% of the transit's depth (SNR 11.8): a companion that bright is a star (eclipsing binary)) |
| 0.8169453 d | 772.7 | 0.563 | 12.54 | 202 | threshold (secondary eclipse at phase 0.665, 97% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 0.9077156 d | 728.4 | 0.593 | 11.44 | 180 | threshold (secondary eclipse at phase 0.703, 99% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-12 b subtracted; 1,916,157 points over 1470.44 d, white noise 242.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.152455 d | 30.48 | 9.07 | 7.136 | 1165 | threshold |
| 1.31701 d | 26.15 | 13.2 | 6.91 | 1018 | alias |
| 18.4374 d | 103.4 | 8.94 | 6.021 | 73 | residue |
| 9.218747 d | 67.64 | 9.44 | 5.748 | 146 | alias |
| 1.285304 d | 27.37 | 7.28 | 5.529 | 1040 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-12 b subtracted; 2,035,972 points over 5605.68 d, white noise 244.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.152426 d | 37.81 | 4.01 | 7.014 | 1298 | alias |
| 18.4373 d | 106.4 | 8.51 | 6.522 | 82 | residue |
| 1.317353 d | 35.98 | 4.18 | 6.331 | 1132 | alias |
| 9.218402 d | 73.46 | 7.92 | 6.168 | 164 | alias (odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (38 and 110 ppm): an eclipsing binary at 18.4368 d?) |
| 1.285263 d | 33.27 | 4.15 | 5.92 | 1167 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

