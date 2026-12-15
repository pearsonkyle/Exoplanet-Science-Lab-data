# Kepler-1494

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123499226 | 3 | 2 min | 47,153 | 2460313 to 2460533 |
| Kepler | kplr007503885 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1494 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | folded (SNR 8.69) | — | 0.01913 +0.00127 −0.00121 | 89.51 +0.11 −0.09 | 0.609 +0.090 −0.117 | 71.44 +4.22 −3.52 | 7.987 +0.449 −0.613 | 366 +50 −45 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455775.39025 ± 0.00833, P 91.0860192 ± 0.00212 d, 337 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1494 b folded, Kepler](figures/Kepler-1494_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1494 b subtracted; 46,839 points over 220.278 d, white noise 26430 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.02834 d | 13150 | 1.14 | 6.105 | 6 | candidate |
| 43.08359 d | 10710 | 3.27 | 5.873 | 3 | candidate |
| 43.55374 d | 12400 | 2.26 | 5.74 | 3 | candidate |
| 16.55538 d | 10680 | 1.72 | 5.721 | 5 | candidate |
| 14.51556 d | 7998 | 3.06 | 5.69 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1494 b subtracted; 54,794 points over 1238.54 d, white noise 452.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.02332 d | 431.5 | 1.48 | 5.946 | 17 | candidate |
| 17.24848 d | 234.9 | 1.32 | 5.837 | 44 | candidate |
| 25.7618 d | 267.1 | 1.39 | 5.675 | 34 | candidate |
| 37.08278 d | 261.5 | 2.02 | 5.645 | 30 | candidate |
| 2.968096 d | 130.3 | 0.621 | 5.433 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

