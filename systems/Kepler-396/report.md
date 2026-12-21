# Kepler-396

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27769688 | 13 | 2 min | 228,332 | 2458683 to 2460584 |
| Kepler | kplr011253827 | 28 | 29 min, 59 s | 680,823 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.32 d in 5 of 13 sectors; over 10 d on a star of V 12.3: PDC may have taken part of it out; 5-95 % range 6.72 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 24.04 mmag (an upper bound).

## Kepler-396 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 6.17) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 26 | 4.87 | 0.03220 +0.00037 −0.00039 | 89.28 +0.07 −0.07 | 0.679 +0.031 −0.039 | 53.78 +2.49 −2.28 | 4.752 +0.041 −0.037 | 1037 +24 −25 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.17; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 26 times over 3.8 yr; T0 2456027.330978 ± 0.002670, P 42.99353201 ± 2.7e-4 d; χ²ᵣ 33.94, scatter 25.81 min (median error 4.87 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1788.2 d, half-amplitude 35.81 ± 3.98 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.89e-11 (near the sampling: an alias is possible).

![O − C of Kepler-396 b](figures/Kepler-396_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.597 +0.196 −0.184 g/cm³, every a/R★ from it): Rp/R★ 0.03218 +0.00039 −0.00036, i 89.28 +0.06 −0.07°, b 0.676 +0.032 −0.033, a/R★ 53.84 +2.11 −2.16.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 820.6 m/s, mass < 13.56 M Jup (95%), e held.

**Long baseline:** 27 times over 15.07 yr (Kepler 26, TESS 1): dP/dt -2242 ± 5580 ms/yr (ΔBIC 3.134). No flag.

![All published times of Kepler-396 b](figures/Kepler-396_b_baseline.svg)

![Kepler-396 b folded, Kepler](figures/Kepler-396_b_kepler_fold.svg)

## Kepler-396 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 7.72 | 0.04171 +0.00129 −0.00116 | 89.92 +0.05 −0.08 | 0.103 +0.113 −0.069 | 73.67 +8.35 −2.26 | 9.505 +0.267 −1.137 | 1740 +109 −95 | ok, 4 windows |
| Kepler | 14 | 12 | 6.59 | 0.04863 +0.00070 −0.00075 | 89.63 +0.06 −0.06 | 0.556 +0.057 −0.068 | 85.75 +4.03 −4.09 | 7.020 +0.068 −0.060 | 2364 +69 −72 | ok, 12 windows |

**All missions on one line:** 16 times over 14.1 yr; T0 2456431.865366 ± 0.011500, P 88.51440226 ± 8.5e-4 d; χ²ᵣ 178.5, scatter 80.64 min (median error 7.03 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 89340 ± 46000 ms/yr (ΔBIC -670.6).

![O − C of Kepler-396 c](figures/Kepler-396_c_oc.svg)

**Kepler and TESS in one fit** (Kepler 12 transits, TESS 4 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04493 +0.00081 −0.00086, i 89.77 +0.08 −0.08°, P 88.512581587 d (+2.1e-4 −1.0e-4), converged. Each mission alone: Kepler 0.048626 ± 0.000724, TESS 0.0417096 ± 0.00122 (4.87σ apart). The missions' own fits give Rp/R★ 4.87σ apart (Kepler 0.04863, TESS 0.04171): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.597 +0.196 −0.184 g/cm³, every a/R★ from it): Rp/R★ 0.04844 +0.00061 −0.00056, i 89.65 +0.05 −0.05°, b 0.535 +0.052 −0.060, a/R★ 87.13 +3.42 −3.49.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 1246 m/s, mass < 25.49 M Jup (95%), e held.

**Long baseline:** 16 times over 14.06 yr (Kepler 12, TESS 4): dP/dt 89340 ± 40800 ms/yr (ΔBIC -2.022). No flag.

![All published times of Kepler-396 c](figures/Kepler-396_c_baseline.svg)

![Kepler-396 c folded, TESS](figures/Kepler-396_c_tess_fold.svg)

![Kepler-396 c folded, Kepler](figures/Kepler-396_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-396 b, Kepler-396 c subtracted; 227,376 points over 1900.98 d, white noise 2289 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.14905 d | 2772 | 2.91 | 10.18 | 2 | residue (single event: one transit carries 54% of the SNR²) |
| 93.89724 d | 1981 | 2.69 | 9.503 | 5 | unstable (single event: one transit carries 59% of the SNR²) |
| 62.59816 d | 1981 | 2.69 | 9.503 | 5 | candidate (single event: one transit carries 59% of the SNR²) |
| 68.49485 d | 1898 | 2.68 | 9.341 | 4 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (3143 and 1449 ppm): an eclipsing binary at 136.9897 d?) |
| 72.77598 d | 1561 | 4.73 | 8.866 | 3 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 15, -4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-396 b, Kepler-396 c subtracted; 677,605 points over 1470.43 d, white noise 68.44 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.32421 d | 396.3 | 3.56 | 14.16 | 13 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 67.7; odd/even depths differ by 7.5σ; odd/even depths differ by 7.6σ (633 and 208 ppm): an eclipsing binary at 194.6484 d?) |
| 48.55518 d | 205.7 | 10.2 | 13.01 | 25 | alias (inconsistent depths: χ²/dof 30.1; odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (126 and 311 ppm): an eclipsing binary at 97.1104 d?) |
| 81.00674 d | 316.9 | 6.03 | 12.74 | 14 | residue (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 49.2; odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (524 and 145 ppm): an eclipsing binary at 162.0135 d?) |
| 92.25319 d | 254.2 | 9.58 | 12.17 | 15 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 35.2; odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (366 and 128 ppm): an eclipsing binary at 184.5064 d?; secondary eclipse at phase 0.791, 79% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 24.27772 d | 133.2 | 10.4 | 11.95 | 49 | alias (inconsistent depths: χ²/dof 24.0; odd/even depths differ by 6.4σ; odd/even depths differ by 5.9σ (204 and 72 ppm): an eclipsing binary at 48.5554 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-396 b, Kepler-396 c subtracted; 905,143 points over 5630.8 d, white noise 313.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.47152 d | 546.5 | 1.46 | 17.93 | 16 | residue (inconsistent depths: χ²/dof 43.4; odd/even depths differ by 7.9σ) |
| 84.31543 d | 404.1 | 5.37 | 16.77 | 16 | unstable (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 63.9; odd/even depths differ by 15.8σ; odd/even depths differ by 14.5σ (856 and 157 ppm): an eclipsing binary at 168.6309 d?; odd/even transits offset by -128.9 min (7.3σ): an eccentric eclipsing binary at 168.6309 d?; secondary eclipse at phase 0.487, 64% of the transit's depth (SNR 12.8): a companion that bright is a star (eclipsing binary)) |
| 99.45462 d | 421.5 | 3.25 | 16.56 | 16 | unstable (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 96.7; odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (623 and 328 ppm): an eclipsing binary at 198.9092 d?; secondary eclipse at phase 0.327, 65% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 65.57998 d | 228.4 | 10.4 | 15.91 | 25 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 49.2; odd/even depths differ by 9.3σ; odd/even depths differ by 8.9σ (377 and 122 ppm): an eclipsing binary at 131.1600 d?; odd/even transits offset by -113.7 min (3.7σ): an eccentric eclipsing binary at 131.1600 d?; secondary eclipse at phase 0.192, 46% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 48.55493 d | 213 | 9.57 | 15.7 | 31 | unstable (inconsistent depths: χ²/dof 35.0; odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (128 and 324 ppm): an eclipsing binary at 97.1099 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

