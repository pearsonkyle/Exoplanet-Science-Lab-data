# Kepler-1745

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270525576 | 2 | 2 min | 36,372 | 2460507 to 2460559 |
| Kepler | kplr007287415 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1745 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 450 | folded (SNR 29.1) | — | 0.01316 +0.00034 −0.00035 | 89.13 +0.60 −0.88 | 0.126 +0.127 −0.087 | 8.29 +0.38 −0.39 | 2.776 +0.150 −0.119 | 173 +9 −9 | ok, 439 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 478 transits folded at one period: T0 2455693.78382 ± 0.00227, P 3.0161896 ± 0.0000163 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1745 b folded, Kepler](figures/Kepler-1745_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1745 b subtracted; 36,177 points over 52.6538 d, white noise 35720 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.49812 d | 32000 | 3.05 | 5.238 | 1 |  (1 transit with data) |
| 1.678016 d | 10880 | 0.423 | 5.219 | 31 | candidate |
| 1.974013 d | 9251 | 0.619 | 4.982 | 27 | candidate |
| 2.605217 d | 8126 | 0.956 | 4.636 | 20 | alias |
| 0.9191479 d | 6250 | 0.582 | 4.61 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1745 b subtracted; 64,553 points over 1459.45 d, white noise 293.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.98203 d | 157 | 2.79 | 5.949 | 28 | candidate |
| 1.860883 d | 78.86 | 0.328 | 5.193 | 0 |  (0 transits with data) |
| 0.640284 d | 38.25 | 0.47 | 5.184 | 0 |  (0 transits with data) |
| 0.8358881 d | 32.76 | 0.696 | 4.712 | 0 |  (0 transits with data) |
| 1.361989 d | 37.44 | 0.773 | 4.468 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

