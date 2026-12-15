# Kepler-163

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271355638 | 4 | 2 min | 69,080 | 2460313 to 2460559 |
| Kepler | kplr010019643 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-163 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 13.3) | — | 0.01021 +0.00037 −0.00040 | 89.27 +0.48 −0.51 | 0.231 +0.155 −0.153 | 18.19 +0.64 −0.60 | 3.188 +0.116 −0.104 | 104 +8 −8 | ok, 171 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 186 transits folded at one period: T0 2455691.72736 ± 0.00276, P 7.8109861 ± 0.0000511 d, 98.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-163 b folded, Kepler](figures/Kepler-163_b_kepler_fold.svg)

## Kepler-163 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | folded (SNR 45.6) | — | 0.02244 +0.00041 −0.00043 | 89.13 +0.11 −0.13 | 0.548 +0.054 −0.056 | 35.95 +1.35 −1.49 | 3.917 +0.046 −0.045 | 503 +18 −19 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 68 transits folded at one period: T0 2455687.85121 ± 0.00335, P 21.3473946 ± 0.00017 d, 501 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-163 c folded, Kepler](figures/Kepler-163_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-163 b, Kepler-163 c subtracted; 68,707 points over 246.344 d, white noise 12730 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.186412 d | 16300 | 2.75 | 30.63 | 12 | unstable (inconsistent depths: χ²/dof 12.2) |
| 16.37216 d | 16980 | 2.94 | 24.23 | 7 | alias (one transit deviates (epoch 14, -5.8σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.500, 82% of the transit's depth (SNR 18.1): a companion that bright is a star (eclipsing binary)) |
| 4.092987 d | 8597 | 3.02 | 23.28 | 23 | alias (inconsistent depths: χ²/dof 24.9; odd/even depths differ by 19.9σ; odd/even depths differ by 19.4σ (1407 and 15627 ppm): an eclipsing binary at 8.1860 d?) |
| 24.55928 d | 17440 | 2.98 | 21.96 | 5 | alias (inconsistent depths: χ²/dof 13.4; secondary eclipse at phase 0.332, 88% of the transit's depth (SNR 16.1): a companion that bright is a star (eclipsing binary)) |
| 12.27962 d | 12240 | 2.67 | 18.74 | 8 | alias (inconsistent depths: χ²/dof 27.0; odd/even depths differ by 11.6σ; odd/even depths differ by 11.4σ (3016 and 18317 ppm): an eclipsing binary at 24.5592 d?; secondary eclipse at phase 0.666, 58% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-163 b, Kepler-163 c subtracted; 64,548 points over 1459.45 d, white noise 220.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.500144 d | 52.63 | 2.01 | 7.445 | 297 | threshold |
| 9.00011 d | 63.54 | 1.81 | 6.041 | 148 | alias |
| 12.19668 d | 67.46 | 2.17 | 5.972 | 107 | candidate |
| 1.500056 d | 21.94 | 1.99 | 5.348 | 895 | alias |
| 6.987733 d | 57.58 | 1.31 | 5.314 | 125 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

