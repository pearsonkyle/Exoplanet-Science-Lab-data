# Kepler-873

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27843860 | 4 | 2 min | 67,406 | 2460368 to 2460584 |
| Kepler | kplr012418724 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-873 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 32.1) | — | 0.02298 +0.00050 −0.00048 | 89.56 +0.30 −0.33 | 0.236 +0.152 −0.160 | 30.47 +0.83 −1.57 | 5.122 +0.071 −0.070 | 528 +23 −22 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455691.92602 ± 0.00443, P 20.5533190 ± 0.000216 d, 527 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-873 b folded, Kepler](figures/Kepler-873_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-873 b subtracted; 67,084 points over 216.64 d, white noise 20550 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.289964 d | 4846 | 0.612 | 5.653 | 41 | candidate |
| 7.036919 d | 7784 | 0.733 | 5.592 | 13 | candidate |
| 31.67162 d | 5635 | 5.45 | 5.259 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 5.047292 d | 6358 | 0.656 | 5.226 | 19 | candidate |
| 13.78591 d | 5994 | 1.74 | 5.211 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-873 b subtracted; 64,574 points over 1459.45 d, white noise 386.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.57258 d | 124.1 | 1.41 | 5.474 | 108 | candidate |
| 4.358464 d | 102.7 | 0.822 | 5.362 | 0 |  (0 transits with data) |
| 12.79577 d | 135.4 | 1.28 | 5.102 | 60 | candidate |
| 2.09652 d | 64.42 | 0.832 | 4.918 | 0 |  (0 transits with data) |
| 4.877916 d | 77.21 | 1.34 | 4.911 | 198 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

