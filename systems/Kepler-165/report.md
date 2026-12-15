# Kepler-165

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123129877 | 5 | 2 min | 78,562 | 2460313 to 2460559 |
| Kepler | kplr010577994 | 19 | 29 min, 59 s | 275,952 | 2454965 to 2456424 |

## Kepler-165 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.81) | — | — | — | — | — | — | — | not run |
| Kepler | 143 | folded (SNR 39.1) | — | 0.02370 +0.00049 −0.00054 | 88.93 +0.32 −0.27 | 0.393 +0.080 −0.108 | 21.17 +0.85 −0.85 | 2.792 +0.040 −0.037 | 562 +23 −25 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 154 transits folded at one period: T0 2455696.89296 ± 0.00243, P 8.1808725 ± 0.0000471 d, 568 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-165 b folded, Kepler](figures/Kepler-165_b_kepler_fold.svg)

## Kepler-165 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 37.1) | — | 0.02734 +0.00061 −0.00072 | 88.97 +0.14 −0.13 | 0.573 +0.052 −0.062 | 31.86 +1.25 −1.19 | 3.124 +0.092 −0.073 | 747 +34 −39 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455693.87868 ± 0.00256, P 15.3129504 ± 0.0000931 d, 718 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-165 c folded, Kepler](figures/Kepler-165_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-165 b, Kepler-165 c subtracted; 78,094 points over 246.346 d, white noise 14690 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.584281 d | 4688 | 1.03 | 5.976 | 16 | candidate |
| 16.22336 d | 4687 | 2.3 | 5.551 | 7 | alias |
| 21.48239 d | 4155 | 3.37 | 5.286 | 6 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 4.4σ; another planet's transit or a gap's edge?)) |
| 2.769934 d | 1254 | 3.92 | 5.067 | 42 | candidate (one transit deviates (epoch 10, 6.1σ; another planet's transit or a gap's edge?)) |
| 9.548415 d | 3373 | 1.74 | 4.992 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-165 b, Kepler-165 c subtracted; 275,135 points over 1459.46 d, white noise 369.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.44348 d | 394.8 | 1.72 | 6.5 | 13 | candidate |
| 1.331944 d | 88.09 | 0.392 | 5.639 | 116 | alias |
| 4.652013 d | 92.35 | 1.11 | 5.364 | 93 | candidate |
| 2.392864 d | 89.21 | 0.61 | 5.353 | 64 | alias |
| 2.117037 d | 93.95 | 0.495 | 5.334 | 71 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

