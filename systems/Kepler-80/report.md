# Kepler-80

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184296619 | 5 | 2 min | 91,649 | 2459420 to 2460559 |
| Kepler | kplr004852528 | 31 | 29 min, 59 s | 1,027,873 | 2454965 to 2456424 |

## Kepler-80 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.99) | — | — | — | — | — | — | — | not run |
| Kepler | 154 | 136 | 6.39 | 0.03658 +0.00058 −0.00054 | 88.46 +0.22 −0.23 | 0.528 +0.057 −0.055 | 19.56 +0.81 −0.70 | 2.457 +0.025 −0.028 | 1338 +43 −39 | ok, not converged, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.99; 7.1 and above the same search at other phases are needed).

Kepler fit: 68 of 136 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 136 times over 4.0 yr; T0 2455700.719203 ± 0.000616, P 7.05352874 ± 1.1e-5 d; χ²ᵣ 2.854, scatter 11.25 min (median error 6.39 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 193.15 d, half-amplitude 8.528 ± 0.759 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.2e-9.

![O − C of Kepler-80 b](figures/Kepler-80_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-80 b folded, Kepler](figures/Kepler-80_b_kepler_fold.svg)

## Kepler-80 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | 108 | 5.97 | 0.03808 +0.00075 −0.00054 | 88.34 +0.16 −0.10 | 0.680 +0.021 −0.041 | 23.29 +0.94 −0.65 | 2.454 +0.021 −0.031 | 1450 +58 −41 | ok, not converged, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 69 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 108 times over 3.9 yr; T0 2455715.086074 ± 0.000686, P 9.52162917 ± 1.6e-5 d; χ²ᵣ 3.165, scatter 10.78 min (median error 5.97 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 193.66 d, half-amplitude 8.679 ± 0.824 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.22e-7.

![O − C of Kepler-80 c](figures/Kepler-80_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-80 c folded, Kepler](figures/Kepler-80_c_kepler_fold.svg)

## Kepler-80 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 353 | folded (SNR 30.6) | — | 0.01994 +0.00083 −0.00081 | 88.09 +0.84 −0.61 | 0.379 +0.105 −0.162 | 11.31 +0.43 −0.41 | 1.961 +0.067 −0.055 | 397 +34 −32 | ok, not converged, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 376 transits folded at one period: T0 2455695.12970 ± 0.00174, P 3.0721359 ± 0.0000127 d, 378 ppm in the fold.

Kepler fit: 76 of 227 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-80 d folded, Kepler](figures/Kepler-80_d_kepler_fold.svg)

## Kepler-80 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 26.3) | — | 0.01958 +0.00080 −0.00079 | 88.11 +0.43 −0.37 | 0.489 +0.077 −0.098 | 14.89 +0.57 −0.53 | 2.132 +0.073 −0.069 | 384 +32 −30 | ok, not converged, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455692.26806 ± 0.00162, P 4.6453660 ± 0.0000179 d, 409 ppm in the fold.

Kepler fit: 81 of 161 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-80 e folded, Kepler](figures/Kepler-80_e_kepler_fold.svg)

## Kepler-80 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 131 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 1088 | folded (SNR 30.7) | — | 0.01604 +0.00062 −0.00068 | 88.56 +1.01 −1.50 | 0.127 +0.133 −0.089 | 5.10 +0.16 −0.15 | 1.490 +0.046 −0.049 | 257 +20 −21 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1146 transits folded at one period: T0 2455694.41866 ± 0.00124, P 0.9867853 ± 0.0000029 d, 248 ppm in the fold.

Kepler fit: 141 of 704 windows fitted (one in 5), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the amplitude is not measured: K < 63290 m/s, mass < 311.8 M Jup (95%), e held.

![Kepler-80 f folded, Kepler](figures/Kepler-80_f_kepler_fold.svg)

## Kepler-80 g

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | not recovered (fold SNR 7.09) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.09; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-80 b, Kepler-80 c, Kepler-80 d, Kepler-80 e, Kepler-80 f, Kepler-80 g subtracted; 91,351 points over 1139.21 d, white noise 24890 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.538646 d | 5148 | 0.467 | 6.088 | 86 | alias |
| 69.38947 d | 10750 | 2.38 | 5.724 | 3 | candidate |
| 84.7655 d | 10750 | 2.38 | 5.72 | 3 | untested |
| 2.016684 d | 5912 | 0.388 | 5.459 | 63 | alias |
| 14.89062 d | 9202 | 1.09 | 5.39 | 9 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-80 b, Kepler-80 c, Kepler-80 d, Kepler-80 e, Kepler-80 f, Kepler-80 g subtracted; 1,025,054 points over 1459.46 d, white noise 1605 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Listed: 94.73451 d (1117 ppm, SNR 11.54, 9 transits); 93.21808 d (871.5 ppm, SNR 10.87, 11 transits); 73.9429 d (910.6 ppm, SNR 10.83, 11 transits); 79.68942 d (678.3 ppm, SNR 9.755, 14 transits); 61.36977 d (704.3 ppm, SNR 9.346, 11 transits); 42.07134 d (547.3 ppm, SNR 8.78, 14 transits); 32.31728 d (454.3 ppm, SNR 8.599, 24 transits); 23.96091 d (395 ppm, SNR 8.55, 32 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.73451 d | 1117 | 1.11 | 11.54 | 9 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 19.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (1314 and 494 ppm): an eclipsing binary at 189.4690 d?) |
| 93.21808 d | 871.5 | 1.51 | 10.87 | 11 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 20.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (1146 and 308 ppm): an eclipsing binary at 186.4362 d?) |
| 73.9429 d | 910.6 | 1.22 | 10.83 | 11 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 20.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (1603 and 286 ppm): an eclipsing binary at 147.8858 d?) |
| 79.68942 d | 678.3 | 1.47 | 9.755 | 14 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 20.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.4σ (344 and 962 ppm): an eclipsing binary at 159.3788 d?) |
| 58.57469 d | 649.6 | 1.23 | 9.487 | 14 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 24, 21.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 5.7σ (253 and 1035 ppm): an eclipsing binary at 117.1494 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

