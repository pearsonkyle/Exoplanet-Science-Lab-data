# Kepler-30

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399794329 | 5 | 2 min | 86,088 | 2458683 to 2460533 |
| Kepler | kplr003832474 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 27.93 ppt. ZTF g: 16.31 d in 2 of 8 seasons, rms beyond its errors 10.96 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 5.863 mmag (an upper bound). Rotation period: **16.31 d** (ZTF g).

## Kepler-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | not recovered (fold SNR 5.65) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.65; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-30 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 13.9 | 0.12807 +0.00844 −0.00716 | 89.75 +0.15 −0.16 | 0.342 +0.210 −0.208 | 77.56 +3.62 −3.94 | 6.387 +0.340 −0.435 | 16401 +2233 −1783 | ok, 3 windows |
| Kepler | 20 | 20 | 1.09 | 0.13254 +0.00087 −0.00077 | 89.72 +0.03 −0.03 | 0.375 +0.033 −0.034 | 74.87 +0.88 −0.96 | 6.635 +0.022 −0.023 | 17566 +232 −204 | ok, 20 windows |

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**All missions on one line:** 23 times over 14.9 yr; T0 2455861.114943 ± 0.003490, P 60.32577972 ± 5.6e-4 d; χ²ᵣ 393.7, scatter 43.66 min (median error 1.09 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 978.39 d, half-amplitude 31.91 ± 0.361 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.21e-8.

![O − C of Kepler-30 c](figures/Kepler-30_c_oc.svg)

**Kepler and TESS in one fit** (Kepler 20 transits, TESS 3 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.13210 +0.00094 −0.00096, i 89.73 +0.04 −0.03°, P 60.325858391 d (+2.7e-5 −2.8e-5), converged. Each mission alone: Kepler 0.132538 ± 0.000822, TESS 0.128068 ± 0.0078 (0.57σ apart).

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.175 +0.094 −0.088 g/cm³, every a/R★ from it): Rp/R★ 0.13156 +0.00084 −0.00095, i 89.74 +0.04 −0.03°, b 0.344 +0.038 −0.044, a/R★ 74.79 +1.07 −1.02.

**Velocities:** no velocities.

**Long baseline:** 23 times over 14.86 yr (Kepler 20, TESS 3): dP/dt 5174 ± 23700 ms/yr (ΔBIC 3.088). No flag.

![All published times of Kepler-30 c](figures/Kepler-30_c_baseline.svg)

![Kepler-30 c folded, TESS](figures/Kepler-30_c_tess_fold.svg)

![Kepler-30 c folded, Kepler](figures/Kepler-30_c_kepler_fold.svg)

## Kepler-30 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 7 | 3.24 | 0.09122 +0.00127 −0.00107 | 89.92 +0.05 −0.06 | 0.174 +0.143 −0.120 | 132.72 +2.36 −4.32 | 8.918 +0.078 −0.079 | 8321 +233 −193 | ok, 7 windows |

**All missions on one line:** 7 times over 3.1 yr; T0 2455560.062430 ± 0.014200, P 143.21292793 ± 5.0e-3 d; χ²ᵣ 258.6, scatter 46.91 min (median error 3.24 min). Flags: excess scatter.

![O − C of Kepler-30 d](figures/Kepler-30_d_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.175 +0.094 −0.088 g/cm³, every a/R★ from it): Rp/R★ 0.09335 +0.00070 −0.00074, i 89.90 +0.03 −0.03°, b 0.240 +0.058 −0.076, a/R★ 133.10 +1.90 −1.81.

**Velocities:** no velocities.

![Kepler-30 d folded, Kepler](figures/Kepler-30_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-30 b, Kepler-30 c, Kepler-30 d subtracted; 85,688 points over 1849.78 d, white noise 30490 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.40485 d | 12140 | 5.42 | 7.668 | 4 | alias (single event: one transit carries 70% of the SNR²) |
| 63.1101 d | 15520 | 4.19 | 7.642 | 2 | residue (single event: one transit carries 78% of the SNR²) |
| 77.25816 d | 15710 | 4.18 | 7.402 | 2 | unstable (single event: one transit carries 83% of the SNR²) |
| 73.74643 d | 15710 | 4.18 | 7.402 | 2 | unstable (single event: one transit carries 83% of the SNR²) |
| 50.70067 d | 15710 | 4.18 | 7.402 | 2 | unstable (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-30 b, Kepler-30 c, Kepler-30 d subtracted; 1,286,569 points over 1459.46 d, white noise 2526 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.49612 d | 371.9 | 4.59 | 11.15 | 44 | residue (inconsistent depths: χ²/dof 10.4) |
| 73.06947 d | 495 | 4.45 | 8.95 | 16 | unstable (inconsistent depths: χ²/dof 10.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (650 and 301 ppm): an eclipsing binary at 146.1389 d?) |
| 14.7479 d | 221 | 4.24 | 8.932 | 88 | alias (inconsistent depths: χ²/dof 5.8; odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (386 and 68 ppm): an eclipsing binary at 29.4958 d?) |
| 88.4716 d | 483.4 | 4.74 | 8.637 | 14 | unstable (inconsistent depths: χ²/dof 12.2) |
| 9.832224 d | 152.9 | 4.94 | 8.281 | 128 | alias (inconsistent depths: χ²/dof 4.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-30 b, Kepler-30 c, Kepler-30 d subtracted; 1,372,257 points over 5568.62 d, white noise 2584 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.49597 d | 404.7 | 3.88 | 11.3 | 48 | residue (inconsistent depths: χ²/dof 9.7; odd/even transits offset by 40.8 min (3.7σ): an eccentric eclipsing binary at 58.9919 d?) |
| 73.06866 d | 477.1 | 4.82 | 9.473 | 19 | unstable (inconsistent depths: χ²/dof 9.5; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (617 and 300 ppm): an eclipsing binary at 146.1373 d?) |
| 14.74801 d | 221.3 | 4.24 | 9.312 | 95 | alias (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (385 and 72 ppm): an eclipsing binary at 29.4960 d?) |
| 88.47164 d | 483.8 | 4.75 | 8.982 | 16 | unstable (inconsistent depths: χ²/dof 11.7) |
| 78.97325 d | 307.3 | 7.43 | 7.976 | 16 | unstable (one transit deviates (epoch 13, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

