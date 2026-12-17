# Kepler-438

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 336266673 | 8 | 30 min, 2 min | 122,580 | 2458683 to 2460533 |
| Kepler | kplr006497146 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-438 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 11.2) | — | 0.01594 +0.00083 −0.00081 | 89.70 +0.19 −0.17 | 0.379 +0.165 −0.240 | 71.80 +5.20 −5.52 | 3.492 +0.195 −0.155 | 254 +27 −25 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455708.26435 ± 0.00308, P 35.2333010 ± 0.000258 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-438 b folded, Kepler](figures/Kepler-438_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-438 b subtracted; 122,027 points over 1849.77 d, white noise 9380 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.90659 d | 9471 | 0.809 | 6.688 | 2 | candidate |
| 13.18835 d | 4504 | 0.572 | 6.384 | 13 | alias |
| 99.94415 d | 12450 | 0.566 | 6.17 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 28.89841 d | 5169 | 0.86 | 6.029 | 6 | candidate |
| 5.733921 d | 2749 | 0.517 | 5.812 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-438 b subtracted; 64,539 points over 1459.45 d, white noise 324.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.96151 d | 213.7 | 0.875 | 6.594 | 0 |  (0 transits with data) |
| 19.34921 d | 171.1 | 1.22 | 6.351 | 31 | candidate |
| 25.58327 d | 216.4 | 1.01 | 6.273 | 6 | candidate |
| 0.648425 d | 57.85 | 0.335 | 6.074 | 0 |  (0 transits with data) |
| 2.099305 d | 76 | 0.63 | 6.058 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

