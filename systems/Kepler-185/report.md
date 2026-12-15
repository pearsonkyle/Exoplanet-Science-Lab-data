# Kepler-185

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123490444 | 3 | 2 min | 46,042 | 2460313 to 2460533 |
| Kepler | kplr008008206 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-185 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 819 | folded (SNR 27.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 878 transits folded at one period: T0 2455694.19838 ± 0.00135, P 1.6329198 ± 0.00000525 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-185 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 29.3) | — | 0.02313 +0.00057 −0.00057 | 89.00 +0.08 −0.08 | 0.700 +0.032 −0.036 | 40.22 +1.54 −1.30 | 2.929 +0.095 −0.070 | 535 +27 −26 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455702.49110 ± 0.00241, P 20.7290047 ± 0.000119 d, 479 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-185 c folded, Kepler](figures/Kepler-185_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-185 b, Kepler-185 c subtracted; 45,722 points over 220.277 d, white noise 10700 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.306099 d | 4609 | 0.759 | 5.958 | 11 | candidate |
| 2.258867 d | 1435 | 2.29 | 5.503 | 33 | candidate |
| 2.514321 d | 3504 | 0.377 | 5.075 | 28 | candidate |
| 1.129527 d | 959.5 | 2.24 | 4.844 | 59 | alias |
| 0.6263451 d | 1530 | 0.484 | 4.832 | 102 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-185 b, Kepler-185 c subtracted; 64,583 points over 1459.45 d, white noise 251.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.22848 d | 263.2 | 2.05 | 6.665 | 15 | candidate |
| 84.35223 d | 164.1 | 4.14 | 6.363 | 17 | candidate |
| 3.304346 d | 51.61 | 1.3 | 5.259 | 253 | candidate |
| 0.5949047 d | 41.22 | 0.342 | 5.069 | 0 |  (0 transits with data) |
| 1.474073 d | 26.75 | 1.71 | 4.714 | 885 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

