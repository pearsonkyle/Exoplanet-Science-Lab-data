# Kepler-9

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120571842 | 7 | 2 min, 10 min | 67,524 | 2458683 to 2460533 |
| Kepler | kplr003323887 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 45.38 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | 44 | 1.05 | 0.07802 +0.00042 −0.00040 | 88.91 +0.05 −0.05 | 0.592 +0.018 −0.020 | 31.22 +0.49 −0.47 | 4.249 +0.014 −0.014 | 6087 +66 −63 | ok, not converged, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (2 passes).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 44 times over 3.6 yr; T0 2455612.685276 ± 0.040400, P 19.24963751 ± 2.1e-3 d; χ²ᵣ 140800, scatter 391.1 min (median error 1.05 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1294.5 d, half-amplitude 514.8 ± 0.228 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.07e-25 (near the sampling: an alias is possible).

![O − C of Kepler-9 b](figures/Kepler-9_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.065 −0.054 g/cm³, every a/R★ from it): Rp/R★ 0.07827 +0.00038 −0.00038, i 88.83 +0.05 −0.04°, b 0.620 +0.015 −0.017, a/R★ 30.38 +0.45 −0.39.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 13070 m/s, mass < 196.2 M Jup (95%), e held. The catalogue: K 9.56 m/s, 0.13655099 M Jup, e 0.0609.

![Kepler-9 b folded, Kepler](figures/Kepler-9_b_kepler_fold.svg)

## Kepler-9 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | part by part | — | 0.07620 +0.00040 −0.00041 | 89.09 +0.03 −0.02 | 0.770 +0.009 −0.011 | 48.57 +0.84 −0.66 | 4.627 +0.021 −0.020 | 5806 +61 −62 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2455044.48814 ± null, P 39.1110023 ± 0.0609 d, 74.1 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.065 −0.054 g/cm³, every a/R★ from it): Rp/R★ 0.07583 +0.00039 −0.00036, i 89.10 +0.02 −0.02°, b 0.770 +0.008 −0.009, a/R★ 48.73 +0.73 −0.62.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 7697 m/s, mass < 140.6 M Jup (95%), e held. The catalogue: K 5.06829 m/s, 0.09407545 M Jup, e 0.06691.

![Kepler-9 c folded, Kepler](figures/Kepler-9_c_kepler_fold.svg)

## Kepler-9 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 115 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 792 | folded (SNR 39.4) | — | 0.01353 +0.00052 −0.00048 | 88.11 +1.32 −1.54 | 0.198 +0.149 −0.137 | 5.95 +0.19 −0.19 | 2.021 +0.066 −0.056 | 183 +14 −13 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 849 transits folded at one period: T0 2455696.87601 ± 0.00171, P 1.5929612 ± 0.00000652 d, 206 ppm in the fold.

Kepler fit: 124 of 743 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.431 +0.065 −0.054 g/cm³, every a/R★ from it): Rp/R★ 0.01294 +0.00150 −0.00146, i 87.18 +1.94 −2.44°, b 0.283 +0.244 −0.194, a/R★ 5.77 +0.09 −0.07.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 20920 m/s, mass < 133.2 M Jup (95%), e held. The catalogue: K 4.53474 m/s, 0.026473 M Jup, e 0.

![Kepler-9 d folded, Kepler](figures/Kepler-9_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-9 b, Kepler-9 c, Kepler-9 d subtracted; 67,173 points over 1849.78 d, white noise 20020 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.9955 d | 47420 | 2.79 | 11.95 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 73.5964 d | 47410 | 2.79 | 11.94 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 90.38087 d | 41350 | 2.79 | 11.83 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 7, -4.2σ; another planet's transit or a gap's edge?)) |
| 72.30469 d | 41350 | 2.79 | 11.83 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 9, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.0σ (13424 and 49202 ppm): an eclipsing binary at 144.6094 d?) |
| 68.02739 d | 46400 | 3.6 | 11.56 | 2 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-9 b, Kepler-9 c, Kepler-9 d subtracted; 1,205,492 points over 1456.32 d, white noise 960.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.5. Listed: 39.07164 d (2420 ppm, SNR 134.8, 34 transits); 38.83182 d (1057 ppm, SNR 83.33, 32 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.07164 d | 2420 | 3.91 | 134.8 | 34 | threshold (inconsistent depths: χ²/dof 737.4; odd/even depths differ by 11.2σ; odd/even depths differ by 11.3σ (2617 and 2211 ppm): an eclipsing binary at 78.1433 d?; secondary eclipse at phase 0.010, 322 ppm (SNR 18.1): the planet's dayside, or an eclipsing binary) |
| 78.1394 d | 2588 | 4.02 | 105 | 17 | alias (inconsistent depths: χ²/dof 771.4; odd/even depths differ by 18.3σ; odd/even depths differ by 18.7σ (3135 and 2203 ppm): an eclipsing binary at 156.2788 d?; odd/even transits offset by 8.5 min (6.1σ): an eccentric eclipsing binary at 156.2788 d?; secondary eclipse at phase 0.500, 83% of the transit's depth (SNR 84.0): a companion that bright is a star (eclipsing binary)) |
| 19.53621 d | 1245 | 4 | 97.06 | 65 | residue (inconsistent depths: χ²/dof 511.0; odd/even depths differ by 92.0σ; odd/even depths differ by 92.0σ (12 and 2377 ppm): an eclipsing binary at 39.0724 d?) |
| 38.83182 d | 1057 | 8.47 | 83.33 | 32 | threshold (inconsistent depths: χ²/dof 371.8; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1004 and 1111 ppm): an eclipsing binary at 77.6636 d?) |
| 13.02359 d | 856.6 | 4.06 | 80.12 | 91 | alias (inconsistent depths: χ²/dof 402.7; odd/even depths differ by 11.7σ; odd/even depths differ by 11.5σ (986 and 740 ppm): an eclipsing binary at 26.0472 d?; secondary eclipse at phase 0.028, 130 ppm (SNR 12.4): the planet's dayside, or an eclipsing binary) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-9 b, Kepler-9 c, Kepler-9 d subtracted; 1,243,444 points over 5559.27 d, white noise 978 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.98578 d | 857 | 3.15 | 27.62 | 17 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 247.7; odd/even depths differ by 6.2σ; odd/even depths differ by 6.4σ (1135 and 726 ppm): an eclipsing binary at 171.9716 d?; odd/even transits offset by 48.0 min (10.5σ): an eccentric eclipsing binary at 171.9716 d?) |
| 57.68085 d | 635.5 | 3.67 | 26.23 | 24 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 234.7; odd/even depths differ by 21.4σ; odd/even depths differ by 20.8σ (83 and 1096 ppm): an eclipsing binary at 115.3617 d?) |
| 19.22915 d | 435.8 | 2.52 | 23.36 | 57 | residue (inconsistent depths: χ²/dof 112.1; odd/even depths differ by 11.6σ; odd/even depths differ by 11.5σ (233 and 664 ppm): an eclipsing binary at 38.4583 d?) |
| 62.49944 d | 554.7 | 3.48 | 23.26 | 24 | residue (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 217.6; odd/even depths differ by 23.1σ; odd/even depths differ by 23.2σ (13 and 1119 ppm): an eclipsing binary at 124.9989 d?) |
| 96.63295 d | 904.5 | 2.34 | 22.66 | 13 | residue (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 219.9; odd/even depths differ by 16.4σ; odd/even depths differ by 15.5σ (1372 and 60 ppm): an eclipsing binary at 193.2659 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

