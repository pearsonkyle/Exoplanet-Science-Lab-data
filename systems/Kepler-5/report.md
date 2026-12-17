# Kepler-5

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268823307 | 9 | 30 min, 2 min | 130,315 | 2458683 to 2460559 |
| Kepler | kplr008191672 | 39 | 29 min, 59 s | 1,392,690 | 2454954 to 2456424 |

## Kepler-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | 56 | 6.1 | 0.07991 +0.00091 −0.00088 | 87.46 +1.39 −1.12 | 0.277 +0.108 −0.147 | 6.27 +0.18 −0.23 | 4.541 +0.036 −0.037 | 6386 +146 −140 | ok, 56 windows |
| Kepler | 374 | 374 | 0.431 | 0.07892 +0.00012 −0.00012 | 88.44 +0.28 −0.27 | 0.173 +0.029 −0.030 | 6.38 +0.03 −0.03 | 4.547 +0.003 −0.003 | 6229 +18 −19 | ok, not converged, 187 windows |

Kepler fit: Short cadence binned to 300 s in 269 windows (the model integrates over the longer exposure).

Kepler fit: 187 of 374 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 430 times over 15.3 yr; T0 2455630.109888 ± 0.000016, P 3.54846556 ± 1.4e-7 d; χ²ᵣ 1.011, scatter 2.531 min (median error 0.454 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1.576 ± 6.32 ms/yr (ΔBIC 6.001).

![O − C of Kepler-5 b](figures/Kepler-5_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 94 transits, TESS 28 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.07905 +0.00017 −0.00017, i 88.21 +0.42 −0.33°, P 3.5484656903 d (+2.5e-7 −2.4e-7), converged. Each mission alone: Kepler 0.0789241 ± 0.000119, TESS 0.0799125 ± 0.000894 (1.1σ apart).

**Velocities:** no useful velocities.

**Long baseline:** 430 times over 15.34 yr (Kepler 374, TESS 56): dP/dt 1.576 ± 6.32 ms/yr (ΔBIC 6.002). No flag; Q′★ above 2.3e+4 (95%) if the planet raises the tide.

![All published times of Kepler-5 b](figures/Kepler-5_b_baseline.svg)

![Kepler-5 b folded, TESS](figures/Kepler-5_b_tess_fold.svg)

![Kepler-5 b folded, Kepler](figures/Kepler-5_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-5 b subtracted; 129,801 points over 1875.84 d, white noise 5963 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.98873 d | 3665 | 5.6 | 7.135 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 97.77436 d | 2270 | 7.76 | 6.853 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 98.81425 d | 3364 | 5.97 | 6.833 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 72.52948 d | 3201 | 5.14 | 6.803 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 53.58613 d | 2393 | 6.05 | 6.802 | 4 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-5 b subtracted; 1,389,093 points over 1470.42 d, white noise 662.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.54848 d | 44.37 | 7.47 | 21.45 | 375 | residue (inconsistent depths: χ²/dof 4.1) |
| 1.774209 d | 30.18 | 5.96 | 18.05 | 745 | residue (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 9.9σ; odd/even depths differ by 9.9σ (47 and 14 ppm): an eclipsing binary at 3.5484 d?) |
| 7.097 d | 46.95 | 7.51 | 16.21 | 190 | residue (inconsistent depths: χ²/dof 3.8; secondary eclipse at phase 0.507, 72% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |
| 10.64544 d | 53.01 | 7.6 | 15 | 126 | residue (inconsistent depths: χ²/dof 3.5; secondary eclipse at phase 0.669, 73% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |
| 21.29064 d | 62.13 | 7.48 | 12.54 | 65 | alias (inconsistent depths: χ²/dof 3.2; secondary eclipse at phase 0.500, 71% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

