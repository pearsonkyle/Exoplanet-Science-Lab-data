# Kepler-206

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137342279 | 9 | 30 min, 10 min, 2 min | 89,380 | 2458683 to 2460559 |
| Kepler | kplr006442340 | 17 | 29 min, 59 s | 99,683 | 2454954 to 2456424 |

## Kepler-206 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 158 | folded (SNR 19.2) | — | 0.00901 +0.00025 −0.00025 | 89.19 +0.50 −0.56 | 0.216 +0.141 −0.131 | 15.23 +0.42 −0.51 | 3.825 +0.093 −0.088 | 81 +5 −5 | ok, 159 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455690.31497 ± 0.00331, P 7.7819840 ± 0.0000606 d, 80.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-206 b folded, Kepler](figures/Kepler-206_b_kepler_fold.svg)

## Kepler-206 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 33.8) | — | 0.01289 +0.00022 −0.00024 | 89.66 +0.23 −0.33 | 0.124 +0.114 −0.083 | 20.95 +0.30 −0.44 | 4.799 +0.061 −0.048 | 166 +6 −6 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455686.37646 ± 0.00424, P 13.1374911 ± 0.000131 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-206 c folded, Kepler](figures/Kepler-206_c_kepler_fold.svg)

## Kepler-206 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 10.4) | — | 0.00808 +0.00038 −0.00036 | 89.69 +0.22 −0.28 | 0.169 +0.145 −0.119 | 31.28 +0.97 −0.96 | 5.631 +0.199 −0.184 | 65 +6 −6 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455688.30335 ± 0.00566, P 23.4432644 ± 0.000313 d, 63.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-206 d folded, Kepler](figures/Kepler-206_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-206 b, Kepler-206 c, Kepler-206 d subtracted; 88,948 points over 1875.84 d, white noise 5168 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.57774 d | 2304 | 6.37 | 6.571 | 4 | candidate |
| 82.85843 d | 1708 | 9.74 | 6.558 | 5 | candidate |
| 48.36489 d | 2269 | 5.87 | 6.142 | 4 | candidate |
| 62.01933 d | 3393 | 5.37 | 6.128 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 93.02899 d | 3391 | 5.37 | 6.126 | 3 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-206 b, Kepler-206 c, Kepler-206 d subtracted; 99,339 points over 1470.38 d, white noise 131.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.10695 d | 52.14 | 0.955 | 5.08 | 3 | alias |
| 6.214027 d | 27.37 | 1.71 | 4.882 | 199 | candidate |
| 33.90551 d | 55.62 | 2 | 4.572 | 37 | alias |
| 1.806388 d | 17.13 | 0.856 | 4.013 | 14 | alias (odd/even depths differ by 3.6σ) |
| 3.107167 d | 16.84 | 1.37 | 3.819 | 307 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

