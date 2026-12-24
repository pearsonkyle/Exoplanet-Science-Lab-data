# Kepler-199

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184090767 | 8 | 30 min, 2 min | 126,615 | 2458683 to 2460559 |
| Kepler | kplr005113822 | 13 | 29 min, 59 s | 107,411 | 2454965 to 2456424 |

## Kepler-199 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | 35 | 5.14 | 0.03015 +0.00032 −0.00033 | 89.76 +0.16 −0.20 | 0.153 +0.117 −0.104 | 36.27 +0.53 −0.82 | 5.061 +0.049 −0.044 | 909 +19 −20 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 35 times over 3.9 yr; T0 2455572.999079 ± 0.006950, P 23.64116549 ± 3.9e-4 d; χ²ᵣ 145.9, scatter 57.27 min (median error 5.14 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 2300.9 d, half-amplitude 141.4 ± 12.9 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.04e-28 (near the sampling: an alias is possible).

![O − C of Kepler-199 b](figures/Kepler-199_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-199 b folded, Kepler](figures/Kepler-199_b_kepler_fold.svg)

## Kepler-199 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.28) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 4.75 | 0.03203 +0.00043 −0.00043 | 89.81 +0.12 −0.10 | 0.251 +0.111 −0.150 | 74.20 +1.79 −2.58 | 6.917 +0.065 −0.059 | 1026 +28 −27 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.28; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.5 yr; T0 2455583.407412 ± 0.001550, P 67.09316956 ± 2.9e-4 d; χ²ᵣ 3.152, scatter 8.995 min (median error 4.75 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2780 ± 48800 ms/yr (ΔBIC 2.555).

![O − C of Kepler-199 c](figures/Kepler-199_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-199 c folded, Kepler](figures/Kepler-199_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-199 b, Kepler-199 c subtracted; 126,166 points over 1875.84 d, white noise 13930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.0764 d | 113400 | 4.61 | 42.96 | 1 |  (1 transit with data) |
| 99.29209 d | 22600 | 7.2 | 23.8 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 41.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 45.7σ; odd/even depths differ by 45.7σ (3157 and 119313 ppm): an eclipsing binary at 198.5842 d?) |
| 78.01522 d | 22600 | 7.2 | 23.8 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 41.6σ; another planet's transit or a gap's edge?)) |
| 14.16576 d | 6015 | 7.32 | 16.36 | 12 | candidate (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 313.1) |
| 16.92857 d | 14980 | 1.24 | 15.79 | 8 | threshold (one transit deviates (epoch 0, 28.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 7.0σ (25156 and 10656 ppm): an eclipsing binary at 33.8571 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-199 b, Kepler-199 c subtracted; 106,995 points over 1459.46 d, white noise 161.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.72291 d | 10350 | 0.305 | 43.71 | 1 |  (1 transit with data) |
| 73.33615 d | 6992 | 0.374 | 36.12 | 1 | residue (1 transit with data) |
| 86.47227 d | 3132 | 0.395 | 24.57 | 1 | residue (1 transit with data) |
| 93.01615 d | 1989 | 0.446 | 21.71 | 1 | residue (1 transit with data) |
| 82.91257 d | 1399 | 0.39 | 17.44 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
