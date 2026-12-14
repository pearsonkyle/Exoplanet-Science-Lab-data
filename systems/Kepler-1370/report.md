# Kepler-1370

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120253552 | 7 | 30 min, 2 min | 106,126 | 2458683 to 2460533 |
| Kepler | kplr006345732 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1370 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 17.3) | — | 0.01335 +0.00045 −0.00046 | 87.91 +0.19 −0.18 | 0.799 +0.028 −0.037 | 21.85 +1.23 −1.08 | 4.411 +0.210 −0.144 | 178 +12 −12 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455677.52840 ± 0.00372, P 20.2641996 ± 0.000183 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1370 b folded, Kepler](figures/Kepler-1370_b_kepler_fold.svg)

## Kepler-1370 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | folded (SNR 11.8) | — | 0.00803 +0.00033 −0.00035 | 88.07 +0.93 −0.75 | 0.388 +0.121 −0.179 | 11.41 +0.54 −0.58 | 4.630 +0.165 −0.130 | 64 +5 −6 | ok, 138 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 153 transits folded at one period: T0 2455677.67435 ± 0.00396, P 7.4413087 ± 0.0000717 d, 59.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1370 c folded, Kepler](figures/Kepler-1370_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1370 b, Kepler-1370 c subtracted; 105,626 points over 1849.77 d, white noise 20480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.22158 d | 27020 | 1.82 | 10.74 | 4 | candidate |
| 83.54545 d | 36940 | 1.55 | 9.17 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 98.73557 d | 36940 | 1.55 | 9.169 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 94.43854 d | 24020 | 7 | 8.78 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 62.95903 d | 24020 | 7 | 8.78 | 2 | alias (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1370 b, Kepler-1370 c subtracted; 50,006 points over 1426.41 d, white noise 156.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.3845 d | 92.44 | 2.19 | 5.741 | 29 | candidate |
| 1.950742 d | 30.01 | 0.996 | 5.458 | 15 | candidate |
| 4.015788 d | 57.58 | 0.488 | 5.168 | 0 |  (0 transits with data) |
| 5.360433 d | 19.67 | 4.57 | 4.577 | 188 | alias |
| 23.75644 d | 76.74 | 1.21 | 4.485 | 22 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

