# Kepler-704

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237157729 | 3 | 2 min | 48,976 | 2460313 to 2460533 |
| Kepler | kplr006422070 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-704 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 275 | folded (SNR 30.6) | — | 0.02001 +0.00047 −0.00042 | 88.64 +0.92 −1.36 | 0.215 +0.188 −0.145 | 9.07 +0.25 −0.53 | 3.154 +0.047 −0.042 | 401 +19 −16 | ok, 271 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 302 transits folded at one period: T0 2455678.26916 ± 0.00272, P 3.7618127 ± 0.0000248 d, 407 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-704 b folded, Kepler](figures/Kepler-704_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-704 b subtracted; 48,642 points over 220.278 d, white noise 25450 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.99343 d | 15130 | 4.1 | 8.33 | 3 | candidate |
| 44.24791 d | 25570 | 1.69 | 7.529 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 35.39832 d | 25570 | 1.69 | 7.529 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 29.4986 d | 25570 | 1.69 | 7.529 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.67309 d | 12010 | 6.11 | 7.299 | 3 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-704 b subtracted; 50,031 points over 1426.41 d, white noise 485.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.5973 d | 179.2 | 2.11 | 5.729 | 72 | candidate |
| 27.24134 d | 215.7 | 2.47 | 5.356 | 38 | candidate |
| 11.30003 d | 197.6 | 1.17 | 5.191 | 29 | candidate |
| 2.509562 d | 105.6 | 0.706 | 4.696 | 0 |  (0 transits with data) |
| 2.321365 d | 88.92 | 0.919 | 4.686 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

