# Kepler-1916

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26751240 | 2 | 2 min | 33,474 | 2460507 to 2460559 |
| Kepler | kplr010922659 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1916 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 10.3) | — | 0.01784 +0.00103 −0.00097 | 89.34 +0.46 −0.43 | 0.447 +0.199 −0.299 | 38.97 +4.35 −5.30 | 5.553 +0.257 −0.210 | 318 +38 −34 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455800.65995 ± 0.00558, P 31.2546613 ± 0.000488 d, 301 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1916 b folded, Kepler](figures/Kepler-1916_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1916 b subtracted; 33,312 points over 52.654 d, white noise 46610 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.703005 d | 26630 | 0.193 | 6.103 | 25 | candidate |
| 6.846986 d | 21310 | 0.767 | 5.547 | 8 | candidate |
| 1.576601 d | 14200 | 0.425 | 5.201 | 29 | candidate |
| 1.19858 d | 8639 | 0.789 | 5.017 | 39 | candidate |
| 0.8516896 d | 12140 | 0.289 | 4.977 | 53 | alias (odd/even depths differ by 3.1σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1916 b subtracted; 54,775 points over 1238.54 d, white noise 523.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.45353 d | 305.1 | 1 | 5.959 | 1 |  (1 transit with data) |
| 3.382029 d | 180.8 | 0.462 | 5.425 | 0 |  (0 transits with data) |
| 23.50987 d | 330.5 | 0.94 | 5.396 | 0 |  (0 transits with data) |
| 2.151298 d | 132.8 | 0.516 | 5.33 | 0 |  (0 transits with data) |
| 10.59561 d | 265.6 | 0.665 | 5.278 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

