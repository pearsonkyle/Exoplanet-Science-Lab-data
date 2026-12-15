# Kepler-1464

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121123737 | 2 | 2 min | 34,550 | 2460480 to 2460533 |
| Kepler | kplr003632089 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1464 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 15.5) | — | 0.01283 +0.00040 −0.00043 | 88.71 +0.20 −0.18 | 0.584 +0.054 −0.071 | 25.91 +1.22 −1.16 | 7.742 +0.195 −0.132 | 165 +10 −11 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455700.67430 ± 0.00682, P 31.7780847 ± 0.000514 d, 149 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1464 b folded, Kepler](figures/Kepler-1464_b_kepler_fold.svg)

## Kepler-1464 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 251 | folded (SNR 11.2) | — | 0.00827 +0.00040 −0.00040 | 86.12 +1.02 −0.78 | 0.531 +0.088 −0.124 | 7.87 +0.40 −0.35 | 4.494 +0.201 −0.327 | 68 +7 −6 | ok, 248 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 272 transits folded at one period: T0 2455696.46435 ± 0.0039, P 5.3279528 ± 0.0000493 d, 61.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1464 c folded, Kepler](figures/Kepler-1464_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1464 b, Kepler-1464 c subtracted; 34,344 points over 53.2488 d, white noise 10990 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.18523 d | 11920 | 0.807 | 5.875 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 15.59448 d | 3814 | 5.83 | 5.744 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 4.448832 d | 4469 | 0.816 | 5.39 | 9 | candidate |
| 0.6298034 d | 2555 | 0.3 | 5.372 | 75 | candidate |
| 1.728265 d | 3263 | 0.454 | 5.155 | 29 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1464 b, Kepler-1464 c subtracted; 64,568 points over 1459.45 d, white noise 218.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.28861 d | 193.8 | 1.8 | 7.186 | 23 | threshold (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 17, 6.4σ; another planet's transit or a gap's edge?)) |
| 66.43438 d | 177.2 | 2.01 | 6.39 | 20 | candidate |
| 6.858054 d | 40.55 | 2.7 | 5.298 | 193 | candidate |
| 3.805466 d | 51.55 | 0.84 | 5.068 | 0 |  (0 transits with data) |
| 2.341359 d | 49.93 | 0.545 | 5.042 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

