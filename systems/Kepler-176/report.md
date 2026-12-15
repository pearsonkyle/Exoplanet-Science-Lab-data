# Kepler-176

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271159950 | 4 | 2 min | 74,540 | 2460313 to 2460559 |
| Kepler | kplr008037145 | 31 | 29 min, 59 s | 1,038,130 | 2454965 to 2456391 |

## Kepler-176 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 227 | folded (SNR 22.4) | — | 0.01495 +0.00058 −0.00055 | 88.62 +0.57 −0.38 | 0.385 +0.093 −0.150 | 15.92 +0.63 −0.58 | 2.449 +0.073 −0.071 | 223 +18 −16 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 246 transits folded at one period: T0 2455677.67321 ± 0.00209, P 5.4331234 ± 0.0000276 d, 218 ppm in the fold.

Kepler fit: 107 of 213 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-176 b folded, Kepler](figures/Kepler-176_b_kepler_fold.svg)

## Kepler-176 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | 85 | 8.68 | 0.02773 +0.00034 −0.00035 | 89.38 +0.33 −0.23 | 0.303 +0.099 −0.156 | 28.23 +1.02 −1.07 | 3.389 +0.026 −0.022 | 769 +19 −19 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 46 windows (the model integrates over the longer exposure).

**All missions on one line:** 85 times over 3.9 yr; T0 2455730.604590 ± 0.001350, P 12.75927422 ± 4.3e-5 d; χ²ᵣ 5.27, scatter 17.72 min (median error 8.68 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1426.2 d, half-amplitude 21.58 ± 1.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.81e-23 (near the sampling: an alias is possible).

![O − C of Kepler-176 c](figures/Kepler-176_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-176 c folded, Kepler](figures/Kepler-176_c_kepler_fold.svg)

## Kepler-176 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 29.1) | — | 0.02635 +0.00073 −0.00078 | 89.02 +0.07 −0.06 | 0.766 +0.026 −0.035 | 44.52 +1.77 −1.52 | 3.030 +0.111 −0.118 | 694 +39 −41 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455690.51525 ± 0.00241, P 25.7527236 ± 0.000151 d, 571 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-176 d folded, Kepler](figures/Kepler-176_d_kepler_fold.svg)

## Kepler-176 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 8.99) | — | 0.01346 +0.00085 −0.00082 | 89.57 +0.10 −0.08 | 0.530 +0.091 −0.116 | 70.82 +2.80 −2.29 | 4.766 +0.260 −0.291 | 181 +24 −21 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455670.45662 ± 0.00574, P 51.1665365 ± 0.000713 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-176 e folded, Kepler](figures/Kepler-176_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-176 b, Kepler-176 c, Kepler-176 d, Kepler-176 e subtracted; 74,214 points over 246.344 d, white noise 14750 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.800464 d | 5932 | 0.698 | 5.389 | 14 | unstable |
| 0.6760085 d | 1200 | 1.51 | 5.364 | 153 | candidate |
| 1.278832 d | 2718 | 0.547 | 5.324 | 82 | candidate |
| 2.027842 d | 1725 | 2.34 | 5.315 | 50 | alias |
| 1.927988 d | 4116 | 0.362 | 5.199 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-176 b, Kepler-176 c, Kepler-176 d, Kepler-176 e subtracted; 1,035,461 points over 1426.42 d, white noise 1187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.68863 d | 374.5 | 1.94 | 7.734 | 11 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 9, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (566 and 163 ppm): an eclipsing binary at 189.3773 d?) |
| 99.77252 d | 155.1 | 7.28 | 7.308 | 13 | threshold (odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (90 and 244 ppm): an eclipsing binary at 199.5450 d?) |
| 92.31246 d | 207 | 4.25 | 7.15 | 14 | threshold |
| 4.342144 d | 90.02 | 0.756 | 5.984 | 158 | unstable (one transit deviates (epoch 201, 12.1σ; another planet's transit or a gap's edge?)) |
| 4.571492 d | 75.98 | 0.989 | 5.671 | 155 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

