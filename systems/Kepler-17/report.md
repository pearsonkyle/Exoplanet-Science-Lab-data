# Kepler-17

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273874849 | 9 | 2 min | 160,142 | 2459420 to 2460584 |
| Kepler | kplr010619192 | 34 | 29 min, 59 s | 1,271,872 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.53 d in 2 of 9 sectors; over 10 d on a star of V 14.3: PDC may have taken part of it out; 5-95 % range 23.06 ppt. ZTF g: 12.01 d in 2 of 8 seasons, rms beyond its errors 17.48 mmag (an upper bound). ZTF r: 12.22 d in 3 of 10 seasons, rms beyond its errors 10.75 mmag (an upper bound). Rotation period: **12.22 d** (ZTF r).

## Kepler-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 153 | 141 | 3.44 | 0.13712 +0.00126 −0.00112 | 88.88 +0.78 −1.00 | 0.111 +0.096 −0.077 | 5.69 +0.06 −0.09 | 2.271 +0.019 −0.017 | 18802 +346 −307 | ok, 141 windows |
| Kepler | 669 | 666 | 0.316 | 0.13248 +0.00022 −0.00023 | 87.85 +0.19 −0.17 | 0.210 +0.016 −0.018 | 5.60 +0.02 −0.02 | 2.271 +0.002 −0.002 | 17551 +58 −60 | ok, 333 windows |

Kepler fit: Short cadence binned to 300 s in 588 windows (the model integrates over the longer exposure).

Kepler fit: 333 of 666 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 807 times over 15.4 yr; T0 2455741.334699 ± 0.000009, P 1.48571098 ± 3.2e-8 d; χ²ᵣ 1.199, scatter 1.971 min (median error 0.347 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 12.019 d, half-amplitude 0.1168 ± 0.017 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00000447.

![O − C of Kepler-17 b](figures/Kepler-17_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 167 transits, TESS 71 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.13220 +0.00033 −0.00033, i 88.09 +0.30 −0.27°, P 1.4857110012 d (+4.8e-8 −5.2e-8), converged. Each mission alone: Kepler 0.13248 ± 0.000223, TESS 0.137121 ± 0.00119 (3.83σ apart). The missions' own fits give Rp/R★ 3.83σ apart (Kepler 0.1325, TESS 0.1371): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**Transits and velocities in one fit** (12 velocities: HET-HRS · Desert 2011, 12; left out as too coarse for this planet: Gaia RVS): K 425.20 +19.50 −20.90 m/s, mass 2.4930 +0.1980 −0.1930 M Jup (792.4 M⊕), e 0.039 +0.039 −0.029 (consistent with zero: under 0.0995 at 95%). The catalogue: K 419.5 m/s, 2.45 M Jup, e 0.011.

**Long baseline:** 807 times over 15.38 yr (Kepler 666, TESS 141): dP/dt 1.362 ± 1.1 ms/yr (ΔBIC 5.153). No flag; Q′★ above 1.2e+6 (95%) if the planet raises the tide.

![All published times of Kepler-17 b](figures/Kepler-17_b_baseline.svg)

![Kepler-17 b folded, TESS](figures/Kepler-17_b_tess_fold.svg)

![Kepler-17 b folded, Kepler](figures/Kepler-17_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-17 b subtracted; 159,423 points over 1164.34 d, white noise 13570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.041519 d | 12100 | 4.17 | 71.08 | 112 | unstable (inconsistent depths: χ²/dof 134.2; secondary eclipse at phase 0.497, 1316 ppm (SNR 7.6): the planet's dayside, or an eclipsing binary) |
| 1.023518 d | 6708 | 4.49 | 56.38 | 223 | unstable (inconsistent depths: χ²/dof 76.9; odd/even transits offset by -12.7 min (4.2σ): an eccentric eclipsing binary at 2.0470 d?) |
| 4.083042 d | 12530 | 4.05 | 52.12 | 57 | alias (inconsistent depths: χ²/dof 148.7; odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (13537 and 11545 ppm): an eclipsing binary at 8.1661 d?; secondary eclipse at phase 0.503, 95% of the transit's depth (SNR 48.5): a companion that bright is a star (eclipsing binary)) |
| 6.124534 d | 13110 | 4.42 | 45.43 | 37 | alias (inconsistent depths: χ²/dof 154.9; odd/even transits offset by 18.9 min (5.4σ): an eccentric eclipsing binary at 12.2491 d?; secondary eclipse at phase 0.336, 86% of the transit's depth (SNR 39.3): a companion that bright is a star (eclipsing binary)) |
| 0.5108443 d | 3437 | 4.26 | 40.1 | 442 | alias (inconsistent depths: χ²/dof 43.9; odd/even depths differ by 41.5σ; odd/even depths differ by 40.9σ (6970 and -53 ppm): an eclipsing binary at 1.0217 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-17 b subtracted; 1,268,707 points over 1459.46 d, white noise 1171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.971235 d | 351.8 | 0.54 | 13.75 | 293 | residue (inconsistent depths: χ²/dof 2.5; odd/even depths differ by 4.3σ; odd/even transits offset by -10.6 min (4.8σ): an eccentric eclipsing binary at 5.9425 d?; secondary eclipse at phase 0.486, 74% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 1.690489 d | 97.26 | 12.7 | 12.73 | 597 | unstable (inconsistent depths: χ²/dof 2.2) |
| 0.7907514 d | 75.31 | 8.1 | 11.48 | 1261 | threshold (inconsistent depths: χ²/dof 1.7) |
| 0.7003478 d | 68.29 | 5.78 | 10.41 | 1413 | threshold (inconsistent depths: χ²/dof 2.1) |
| 2.37189 d | 119 | 6.62 | 10.06 | 418 | threshold (inconsistent depths: χ²/dof 1.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-17 b subtracted; 1,428,694 points over 5619.82 d, white noise 1185 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.132102 d | 85.77 | 5.64 | 4.801 | 200 | alias (inconsistent depths: χ²/dof 2.2) |
| 10.20914 d | 102.5 | 4.1 | 4.159 | 118 | alias (inconsistent depths: χ²/dof 2.3) |
| 4.082908 d | 63.09 | 3.13 | 3.812 | 297 |  (inconsistent depths: χ²/dof 9.5) |
| 1.022294 d | 38.55 | 0.999 | 3.634 | 1073 |  (inconsistent depths: χ²/dof 1.5) |
| 2.044109 d | 65.24 | 0.678 | 3.574 | 531 |  (inconsistent depths: χ²/dof 1.5) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

