# Kepler-138

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159376971 | 10 | 2 min | 179,506 | 2458683 to 2460559 |
| Kepler | kplr007603200 | 40 | 29 min, 59 s | 1,414,688 | 2454954 to 2456424 |

## Kepler-138 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 14.9) | — | 0.01053 +0.00058 −0.00053 | 88.45 +0.15 −0.13 | 0.775 +0.049 −0.058 | 28.52 +1.19 −1.07 | 1.793 +0.162 −0.161 | 111 +13 −11 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455688.44502 ± 0.00226, P 10.3129873 ± 0.0000548 d, 65.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-138 b folded, Kepler](figures/Kepler-138_b_kepler_fold.svg)

## Kepler-138 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 7.27) | — | 0.02618 +0.00211 −0.00222 | 88.87 +0.25 −0.16 | 0.684 +0.077 −0.143 | 34.60 +1.48 −1.21 | 2.334 +0.288 −0.227 | 685 +115 −111 | ok, 20 windows |
| Kepler | 93 | 92 | 2.36 | 0.02633 +0.00020 −0.00018 | 88.89 +0.06 −0.08 | 0.672 +0.027 −0.020 | 35.01 +0.81 −1.15 | 2.315 +0.007 −0.009 | 693 +11 −9 | ok, not converged, 92 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459627.52458 ± 0.00308, P 13.7808642 ± 0.0000784 d, 619 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 92 times over 4.0 yr; T0 2455782.594204 ± 0.000257, P 13.78107245 ± 9.7e-6 d; χ²ᵣ 2.729, scatter 4.139 min (median error 2.36 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1062.9 d, half-amplitude 3.867 ± 0.34 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.03e-12.

![O − C of Kepler-138 c](figures/Kepler-138_c_oc.svg)

**Velocities:** no useful velocities.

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

**Velocities:** no useful velocities.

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

