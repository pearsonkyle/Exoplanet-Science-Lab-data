# Kepler-881

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158936201 | 2 | 2 min | 30,516 | 2460480 to 2460559 |
| Kepler | kplr009824805 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-881 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 302 | folded (SNR 14.3) | — | 0.01164 +0.00041 −0.00040 | 88.80 +0.81 −0.91 | 0.205 +0.147 −0.138 | 9.75 +0.41 −0.39 | 3.424 +0.130 −0.131 | 136 +10 −9 | ok, 301 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 325 transits folded at one period: T0 2455695.35823 ± 0.00305, P 4.4444959 ± 0.0000322 d, 123 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-881 b folded, Kepler](figures/Kepler-881_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-881 b subtracted; 30,327 points over 79.318 d, white noise 35320 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.84463 d | 17610 | 1.47 | 4.893 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 1.807946 d | 4166 | 2.57 | 4.893 | 24 | candidate |
| 3.621502 d | 6814 | 1.99 | 4.891 | 12 | candidate |
| 5.092087 d | 10100 | 1.32 | 4.857 | 8 | candidate |
| 1.966511 d | 10960 | 0.427 | 4.773 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-881 b subtracted; 64,569 points over 1459.45 d, white noise 349.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.826582 d | 89.66 | 0.569 | 5.3 | 0 |  (0 transits with data) |
| 3.517455 d | 79.45 | 0.871 | 5.146 | 0 |  (0 transits with data) |
| 0.5159018 d | 48.07 | 0.339 | 5.099 | 0 |  (0 transits with data) |
| 1.235873 d | 70.73 | 0.366 | 5.028 | 0 |  (0 transits with data) |
| 1.413292 d | 69.36 | 0.434 | 5.021 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

