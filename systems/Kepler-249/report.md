# Kepler-249

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272942100 | 7 | 2 min, 10 min | 114,610 | 2459420 to 2460559 |
| Kepler | kplr007907423 | 31 | 29 min, 59 s | 1,038,146 | 2454965 to 2456391 |

## Kepler-249 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 30.8) | — | 0.02028 +0.00067 −0.00066 | 88.86 +0.68 −0.62 | 0.283 +0.133 −0.165 | 13.93 +0.53 −0.56 | 1.767 +0.052 −0.044 | 411 +28 −26 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 401 transits folded at one period: T0 2455678.27970 ± 0.00153, P 3.3065455 ± 0.0000123 d, 405 ppm in the fold.

Kepler fit: 106 of 211 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-249 b folded, Kepler](figures/Kepler-249_b_kepler_fold.svg)

## Kepler-249 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 39) | — | 0.02668 +0.00068 −0.00067 | 88.98 +0.40 −0.30 | 0.419 +0.096 −0.152 | 23.41 +1.26 −1.18 | 2.184 +0.036 −0.048 | 712 +37 −35 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455676.01561 ± 0.00188, P 7.1136909 ± 0.0000324 d, 673 ppm in the fold.

Kepler fit: 67 of 133 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-249 c folded, Kepler](figures/Kepler-249_c_kepler_fold.svg)

## Kepler-249 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 26.4) | — | 0.02598 +0.00057 −0.00053 | 89.06 +0.14 −0.11 | 0.633 +0.045 −0.062 | 38.66 +2.15 −1.80 | 2.449 +0.052 −0.051 | 675 +30 −27 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455671.97060 ± 0.00211, P 15.3684401 ± 0.0000786 d, 604 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-249 d folded, Kepler](figures/Kepler-249_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-249 b, Kepler-249 c, Kepler-249 d subtracted; 114,171 points over 1139.21 d, white noise 28340 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.741846 d | 12870 | 0.103 | 6.138 | 59 | candidate |
| 44.77367 d | 13870 | 1.49 | 5.952 | 4 | candidate |
| 4.265514 d | 5632 | 0.828 | 5.889 | 42 | candidate |
| 4.790538 d | 3915 | 2.01 | 5.864 | 37 | candidate |
| 14.64337 d | 6467 | 1.79 | 5.23 | 12 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-249 b, Kepler-249 c, Kepler-249 d subtracted; 1,035,499 points over 1426.42 d, white noise 1847 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.74894 d | 530.7 | 2.35 | 8.014 | 11 | threshold (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 10, 6.7σ; another planet's transit or a gap's edge?)) |
| 5.933958 d | 141.5 | 0.991 | 6.082 | 119 | alias (odd/even depths differ by 3.0σ) |
| 2.227859 d | 62.28 | 1.56 | 5.505 | 557 | alias |
| 3.055192 d | 110.5 | 0.625 | 5.258 | 226 | alias |
| 2.96696 d | 129.3 | 0.428 | 5.17 | 232 | alias (odd/even depths differ by 3.5σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

