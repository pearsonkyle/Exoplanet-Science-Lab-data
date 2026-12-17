# Kepler-319

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121786630 | 9 | 30 min, 10 min, 2 min | 86,626 | 2458683 to 2460533 |
| Kepler | kplr004644952 | 27 | 29 min, 59 s | 680,351 | 2454965 to 2456424 |

## Kepler-319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 283 | folded (SNR 33.5) | — | 0.01676 +0.00050 −0.00055 | 87.70 +0.37 −0.32 | 0.529 +0.055 −0.070 | 13.19 +0.48 −0.44 | 2.195 +0.060 −0.053 | 281 +17 −18 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 308 transits folded at one period: T0 2455692.44536 ± 0.00184, P 4.3627311 ± 0.0000191 d, 270 ppm in the fold.

Kepler fit: 91 of 182 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-319 b folded, Kepler](figures/Kepler-319_b_kepler_fold.svg)

## Kepler-319 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 178 | folded (SNR 62.7) | — | 0.03019 +0.00059 −0.00053 | 87.34 +0.14 −0.13 | 0.826 +0.014 −0.017 | 17.81 +0.67 −0.56 | 1.838 +0.030 −0.030 | 911 +36 −32 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 194 transits folded at one period: T0 2455692.44604 ± 0.00143, P 6.9413537 ± 0.0000236 d, 748 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-319 c folded, Kepler](figures/Kepler-319_c_kepler_fold.svg)

## Kepler-319 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 21.3) | — | 0.02185 +0.00056 −0.00056 | 89.25 +0.07 −0.07 | 0.650 +0.038 −0.041 | 49.42 +1.78 −1.62 | 3.875 +0.089 −0.092 | 477 +25 −24 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455698.85210 ± 0.00301, P 31.7822080 ± 0.000227 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-319 d folded, Kepler](figures/Kepler-319_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-319 b, Kepler-319 c, Kepler-319 d subtracted; 86,155 points over 1849.77 d, white noise 5940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.01824 d | 3891 | 3.49 | 7.57 | 5 | alias |
| 73.93072 d | 6680 | 1.76 | 7.449 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 54.49716 d | 6057 | 2.1 | 7.394 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 94.94842 d | 6791 | 1.94 | 7.29 | 3 | candidate |
| 77.85263 d | 6271 | 2.29 | 6.995 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-319 b, Kepler-319 c, Kepler-319 d subtracted; 678,199 points over 1459.46 d, white noise 172.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8160691 d | 35.81 | 6.98 | 13.97 | 1539 | threshold (inconsistent depths: χ²/dof 4.0) |
| 37.20305 d | 222.9 | 6.17 | 12.4 | 35 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 31.1; odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (304 and 155 ppm): an eclipsing binary at 74.4061 d?) |
| 13.04655 d | 104.2 | 10.9 | 12.3 | 95 | threshold (inconsistent depths: χ²/dof 7.1; secondary eclipse at phase 0.376, 81% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 1.860381 d | 35.5 | 11.2 | 11.39 | 683 | threshold (inconsistent depths: χ²/dof 5.1) |
| 0.7678046 d | 27.64 | 7.43 | 11.35 | 1642 | threshold (inconsistent depths: χ²/dof 3.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

