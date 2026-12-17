# Kepler-398

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137155210 | 9 | 30 min, 2 min | 148,782 | 2458683 to 2460559 |
| Kepler | kplr005185897 | 17 | 29 min, 59 s | 93,045 | 2454954 to 2456415 |

## Kepler-398 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 310 | folded (SNR 33.3) | — | 0.01069 +0.00023 −0.00023 | 89.55 +0.31 −0.48 | 0.109 +0.112 −0.076 | 13.75 +0.27 −0.28 | 2.268 +0.041 −0.041 | 114 +5 −5 | ok, 188 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 336 transits folded at one period: T0 2455685.18791 ± 0.00183, P 4.0814097 ± 0.0000177 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-398 b folded, Kepler](figures/Kepler-398_b_kepler_fold.svg)

## Kepler-398 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 4.68) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 22) | — | 0.01066 +0.00027 −0.00025 | 89.74 +0.18 −0.24 | 0.125 +0.111 −0.086 | 27.53 +0.44 −0.55 | 3.166 +0.039 −0.043 | 114 +6 −5 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455683.12252 ± 0.0028, P 11.4193592 ± 0.0000758 d, 114 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-398 c folded, Kepler](figures/Kepler-398_c_kepler_fold.svg)

## Kepler-398 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 190 | folded (SNR 28.6) | — | 0.01203 +0.00039 −0.00047 | 88.23 +0.19 −0.17 | 0.623 +0.037 −0.056 | 20.04 +0.68 −0.63 | 2.069 +0.076 −0.033 | 145 +10 −11 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455687.47512 ± 0.00178, P 6.8344215 ± 0.0000288 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-398 d folded, Kepler](figures/Kepler-398_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-398 b, Kepler-398 c, Kepler-398 d subtracted; 148,149 points over 1875.84 d, white noise 4946 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.96096 d | 2769 | 3.16 | 6.848 | 2 | candidate (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.3σ (1909 and 4899 ppm): an eclipsing binary at 145.9219 d?) |
| 86.47966 d | 2719 | 1.76 | 6.552 | 4 | candidate (single event: one transit carries 74% of the SNR²) |
| 54.70423 d | 2238 | 2.45 | 6.405 | 4 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 30, 3.7σ; another planet's transit or a gap's edge?)) |
| 77.77561 d | 4228 | 0.956 | 6.378 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 89.10403 d | 2487 | 2.71 | 5.782 | 3 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-398 b, Kepler-398 c, Kepler-398 d subtracted; 92,685 points over 1461.01 d, white noise 119.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.8823 d | 84.53 | 4.4 | 7.955 | 19 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 7.5) |
| 50.12886 d | 57.61 | 5.17 | 7.008 | 27 | alias (inconsistent depths: χ²/dof 5.4) |
| 43.13455 d | 58.86 | 4.9 | 6.956 | 28 | candidate (inconsistent depths: χ²/dof 3.0) |
| 34.26151 d | 47.82 | 4.97 | 6.876 | 39 | residue (inconsistent depths: χ²/dof 4.2) |
| 28.56939 d | 36.68 | 7.11 | 6.751 | 46 | residue (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

