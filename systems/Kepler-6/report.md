# Kepler-6

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27916356 | 9 | 30 min, 2 min, 3 min | 122,437 | 2458683 to 2460395 |
| Kepler | kplr010874614 | 29 | 29 min, 59 s | 1,031,844 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 5.248 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 72 | 66 | 3.63 | 0.09268 +0.00083 −0.00086 | 89.12 +0.61 −0.85 | 0.116 +0.107 −0.080 | 7.47 +0.08 −0.11 | 3.598 +0.029 −0.025 | 8590 +155 −158 | ok, 66 windows |
| Kepler | 310 | 309 | 0.26 | 0.09337 +0.00015 −0.00015 | 88.47 +0.18 −0.17 | 0.199 +0.021 −0.023 | 7.43 +0.03 −0.03 | 3.592 +0.002 −0.002 | 8718 +29 −29 | ok, 155 windows |

Kepler fit: Short cadence binned to 300 s in 219 windows (the model integrates over the longer exposure).

Kepler fit: 155 of 309 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 375 times over 14.9 yr; T0 2455559.375348 ± 0.000012, P 3.23469925 ± 9.2e-8 d; χ²ᵣ 1.136, scatter 3.556 min (median error 0.271 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.503 ± 4.06 ms/yr (ΔBIC 5.771).

![O − C of Kepler-6 b](figures/Kepler-6_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 103 transits, TESS 33 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09351 +0.00020 −0.00020, i 88.27 +0.22 −0.18°, P 3.2346994641 d (+1.6e-7 −1.4e-7), not converged. Each mission alone: Kepler 0.0933706 ± 0.000154, TESS 0.09268 ± 0.000844 (0.8σ apart).

**Transits and velocities in one fit** (8 velocities: HIRES · Dunham 2010, 8; left out as too coarse for this planet: Gaia RVS): K 78.26 +3.10 −3.16 m/s, mass 0.6386 +0.0294 −0.0268 M Jup (203.0 M⊕), e held. The catalogue: K 80.9 m/s, 0.668 M Jup, e 0.

**Long baseline:** 375 times over 14.89 yr (Kepler 309, TESS 66): dP/dt -1.503 ± 4.07 ms/yr (ΔBIC 5.79). No flag; Q′★ above 3.6e+3 (95%) if the planet raises the tide.

![All published times of Kepler-6 b](figures/Kepler-6_b_baseline.svg)

![Kepler-6 b folded, TESS](figures/Kepler-6_b_tess_fold.svg)

![Kepler-6 b folded, Kepler](figures/Kepler-6_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-6 b subtracted; 121,892 points over 1711.37 d, white noise 5284 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.66802 d | 15300 | 3.06 | 14.66 | 2 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.8σ (18504 and 10503 ppm): an eclipsing binary at 195.3360 d?) |
| 57.25367 d | 15300 | 3.06 | 14.66 | 2 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.8σ (18503 and 10497 ppm): an eclipsing binary at 114.5073 d?) |
| 87.5866 d | 14260 | 2.23 | 12.1 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (19601 and 6814 ppm): an eclipsing binary at 175.1732 d?) |
| 93.30232 d | 9791 | 4.75 | 11.66 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 75.75224 d | 7945 | 2.88 | 10.86 | 3 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 22, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.6σ (1955 and 14713 ppm): an eclipsing binary at 151.5045 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-6 b subtracted; 1,029,118 points over 1470.42 d, white noise 606.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.234693 d | 38.37 | 6.91 | 18.75 | 310 | residue (inconsistent depths: χ²/dof 6.6) |
| 1.617359 d | 24.22 | 5.99 | 15.31 | 617 | residue (inconsistent depths: χ²/dof 4.4; odd/even depths differ by 10.8σ; odd/even depths differ by 10.7σ (7 and 41 ppm): an eclipsing binary at 3.2347 d?) |
| 6.469245 d | 39.82 | 6.4 | 13.22 | 158 | residue (inconsistent depths: χ²/dof 6.7; odd/even depths differ by 3.0σ; secondary eclipse at phase 0.502, 97% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 80.86209 d | 125 | 7.43 | 12.09 | 11 | threshold (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 14, 7.2σ; another planet's transit or a gap's edge?)) |
| 32.34748 d | 92.85 | 5.04 | 11.99 | 32 | threshold (inconsistent depths: χ²/dof 8.7; secondary eclipse at phase 0.700, 88% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-6 b subtracted; 1,151,473 points over 5441.2 d, white noise 619.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.234697 d | 43.05 | 5.98 | 19.45 | 382 | residue (inconsistent depths: χ²/dof 6.1) |
| 6.46928 d | 40.04 | 6.95 | 14.1 | 195 | residue (inconsistent depths: χ²/dof 5.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (31 and 50 ppm): an eclipsing binary at 12.9386 d?; secondary eclipse at phase 0.500, 97% of the transit's depth (SNR 13.5): a companion that bright is a star (eclipsing binary)) |
| 12.93868 d | 49.21 | 7.13 | 12.42 | 99 | residue (inconsistent depths: χ²/dof 6.8; secondary eclipse at phase 0.249, 81% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 32.34715 d | 93.68 | 5.04 | 12.22 | 38 | threshold (inconsistent depths: χ²/dof 8.7; secondary eclipse at phase 0.701, 85% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 42.05077 d | 78.88 | 7.04 | 11.24 | 32 | alias (inconsistent depths: χ²/dof 5.8; secondary eclipse at phase 0.769, 68% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

