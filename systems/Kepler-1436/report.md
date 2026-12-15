# Kepler-1436

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273378908 | 2 | 2 min | 31,944 | 2460507 to 2460559 |
| Kepler | kplr009907129 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1436 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 112 | folded (SNR 7.89) | — | 0.01011 +0.00058 −0.00056 | 85.12 +0.78 −0.76 | 0.680 +0.061 −0.077 | 7.98 +0.53 −0.51 | 6.981 +0.312 −0.340 | 102 +12 −11 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455691.59158 ± 0.00868, P 9.7056261 ± 0.0002 d, 78.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1436 b folded, Kepler](figures/Kepler-1436_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1436 b subtracted; 31,765 points over 52.6542 d, white noise 25350 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.4998361 d | 3849 | 0.436 | 5.548 | 89 | candidate |
| 1.99749 d | 5071 | 0.956 | 5.438 | 22 | candidate |
| 0.9989748 d | 3817 | 0.71 | 5.115 | 47 | candidate |
| 2.995557 d | 5796 | 0.897 | 5.09 | 16 | candidate |
| 4.761727 d | 7579 | 0.818 | 5.084 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1436 b subtracted; 51,557 points over 1459.45 d, white noise 332.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.938005 d | 102.7 | 0.545 | 5.461 | 0 |  (0 transits with data) |
| 2.217914 d | 98.57 | 0.377 | 4.955 | 0 |  (0 transits with data) |
| 2.111512 d | 108.8 | 0.289 | 4.429 | 0 |  (0 transits with data) |
| 11.74881 d | 92.57 | 1.6 | 4.241 | 90 | candidate |
| 1.107158 d | 26.75 | 1.48 | 3.789 | 925 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

