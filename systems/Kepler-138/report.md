# Kepler-138

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159376971 | 10 | 2 min | 179,506 | 2458683 to 2460559 |
| Kepler | kplr007603200 | 40 | 29 min, 59 s | 1,414,688 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.843 d in 1 of 10 sectors (not reliable); 5-95 % range 2.828 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-138 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 14.8) | — | 0.00861 +0.00043 −0.00045 | 88.85 +0.30 −0.22 | 0.582 +0.086 −0.159 | 28.60 +1.23 −1.01 | 2.253 +0.255 −0.152 | 74 +8 −8 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455688.44127 ± 0.0019, P 10.3131977 ± 0.0000462 d, 71.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.907 +0.440 −0.358 g/cm³, every a/R★ from it): Rp/R★ 0.00877 +0.00177 −0.00166, i 88.44 +0.49 −0.26°, b 0.766 +0.123 −0.238, a/R★ 28.01 +1.02 −0.88.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 739.6 m/s, mass < 5.34 M Jup (95%), e held.

![Kepler-138 b folded, Kepler](figures/Kepler-138_b_kepler_fold.svg)

## Kepler-138 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 7.27) | — | 0.02621 +0.00194 −0.00221 | 88.89 +0.25 −0.15 | 0.678 +0.074 −0.149 | 34.77 +1.44 −1.37 | 2.335 +0.298 −0.202 | 687 +106 −111 | ok, 20 windows |
| Kepler | 93 | 92 | 2.36 | 0.02633 +0.00020 −0.00018 | 88.89 +0.06 −0.08 | 0.672 +0.027 −0.020 | 35.01 +0.81 −1.15 | 2.315 +0.007 −0.009 | 693 +11 −9 | ok, not converged, 92 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459627.52458 ± 0.00308, P 13.7808642 ± 0.0000784 d, 618 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 92 times over 4.0 yr; T0 2455782.594204 ± 0.000257, P 13.78107245 ± 9.7e-6 d; χ²ᵣ 2.729, scatter 4.139 min (median error 2.36 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1062.9 d, half-amplitude 3.867 ± 0.34 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.03e-12.

![O − C of Kepler-138 c](figures/Kepler-138_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.907 +0.440 −0.358 g/cm³, every a/R★ from it): Rp/R★ 0.02623 +0.00038 −0.00036, i 88.85 +0.09 −0.08°, b 0.685 +0.026 −0.031, a/R★ 33.98 +1.23 −1.07.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1020 m/s, mass < 8.023 M Jup (95%), e held.

![Kepler-138 c folded, TESS](figures/Kepler-138_c_tess_fold.svg)

![Kepler-138 c folded, Kepler](figures/Kepler-138_c_kepler_fold.svg)

## Kepler-138 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | 52 | 4.09 | 0.02741 +0.00049 −0.00052 | 88.95 +0.06 −0.04 | 0.885 +0.010 −0.012 | 47.74 +2.00 −1.38 | 1.939 +0.036 −0.031 | 751 +27 −28 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 38 windows (the model integrates over the longer exposure).

**All missions on one line:** 52 times over 3.9 yr; T0 2455650.497792 ± 0.001270, P 23.08890252 ± 7.4e-5 d; χ²ᵣ 9.693, scatter 13.22 min (median error 4.09 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1013.6 d, half-amplitude 18.4 ± 0.949 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.24e-19.

![O − C of Kepler-138 d](figures/Kepler-138_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.907 +0.440 −0.358 g/cm³, every a/R★ from it): Rp/R★ 0.02697 +0.00045 −0.00044, i 88.94 +0.05 −0.04°, b 0.886 +0.009 −0.012, a/R★ 47.93 +1.74 −1.51.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1036 m/s, mass < 9.64 M Jup (95%), e held.

![Kepler-138 d folded, Kepler](figures/Kepler-138_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-138 b, Kepler-138 c, Kepler-138 d subtracted; 178,761 points over 1875.85 d, white noise 2650 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.92. Listed: 86.50083 d (3083 ppm, SNR 10.78, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.50083 d | 3083 | 1.43 | 10.78 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 18, 4.3σ; another planet's transit or a gap's edge?)) |
| 94.91111 d | 3612 | 1.2 | 10.21 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (5322 and 1902 ppm): an eclipsing binary at 189.8222 d?) |
| 43.25024 d | 2294 | 1.69 | 10.07 | 4 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 37, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (2812 and 959 ppm): an eclipsing binary at 86.5005 d?) |
| 77.81424 d | 3296 | 1.31 | 9.603 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (1355 and 5197 ppm): an eclipsing binary at 155.6285 d?) |
| 96.80593 d | 3201 | 1.31 | 9.555 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 16, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (1362 and 5198 ppm): an eclipsing binary at 193.6119 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-138 b, Kepler-138 c, Kepler-138 d subtracted; 1,410,448 points over 1470.43 d, white noise 429 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.50298 d | 66.33 | 3.25 | 7.572 | 25 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.3) |
| 51.45381 d | 91.88 | 1.75 | 7.538 | 24 | candidate |
| 92.88985 d | 54.23 | 7.23 | 7.379 | 14 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 25.9) |
| 24.34439 d | 74.91 | 1.11 | 7.368 | 44 | unstable (inconsistent depths: χ²/dof 6.1) |
| 34.34767 d | 71.97 | 1.61 | 7.014 | 37 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 5.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-138 b, Kepler-138 c, Kepler-138 d subtracted; 1,589,926 points over 5605.67 d, white noise 438.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.51217 d | 97.53 | 1.76 | 8.329 | 29 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 12.5) |
| 92.88991 d | 54.5 | 7.23 | 7.542 | 17 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 22.0) |
| 51.5171 d | 88.95 | 1.75 | 7.397 | 27 | alias (one transit deviates (epoch 22, 4.1σ; another planet's transit or a gap's edge?)) |
| 29.81042 d | 80.97 | 0.928 | 6.927 | 42 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 6.6) |
| 49.27554 d | 77.55 | 1.46 | 6.61 | 33 | alias (inconsistent depths: χ²/dof 4.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

