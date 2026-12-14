# Kepler-1277

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138969285 | 8 | 2 min | 147,348 | 2459391 to 2460559 |
| Kepler | kplr005374403 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1277 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 12.9) | — | 0.01377 +0.00060 −0.00062 | 89.57 +0.15 −0.12 | 0.432 +0.102 −0.141 | 57.69 +2.35 −2.20 | 4.976 +0.167 −0.238 | 190 +17 −17 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455680.08898 ± 0.00404, P 40.8364317 ± 0.000391 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1277 b folded, Kepler](figures/Kepler-1277_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1277 b subtracted; 146,808 points over 1168.55 d, white noise 12480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.08617 d | 5809 | 1.81 | 6.317 | 4 | candidate |
| 59.3133 d | 5986 | 1.81 | 6.2 | 4 | candidate |
| 86.236 d | 6521 | 1.79 | 5.986 | 3 | candidate |
| 27.50078 d | 3411 | 2.38 | 5.918 | 8 | candidate |
| 53.64762 d | 6151 | 1.29 | 5.718 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1277 b subtracted; 51,618 points over 1459.45 d, white noise 196.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.59099 d | 114.5 | 0.684 | 6.05 | 0 |  (0 transits with data) |
| 24.30579 d | 106.5 | 1.34 | 5.255 | 36 | candidate |
| 6.452007 d | 68.37 | 0.855 | 5.217 | 0 |  (0 transits with data) |
| 33.16986 d | 79.95 | 2.98 | 5.092 | 33 | candidate |
| 10.96275 d | 77.03 | 1.03 | 5.013 | 13 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

