# Kepler-1103

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399951202 | 5 | 2 min | 80,139 | 2460313 to 2460559 |
| Kepler | kplr011499228 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1103 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 25.5) | — | 0.02003 +0.00098 −0.00110 | 88.24 +0.56 −0.44 | 0.829 +0.051 −0.120 | 27.06 +6.99 −4.10 | 3.328 +0.120 −0.123 | 401 +40 −43 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455694.81705 ± 0.00275, P 19.7919480 ± 0.000129 d, 326 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1103 b folded, Kepler](figures/Kepler-1103_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1103 b subtracted; 79,669 points over 246.343 d, white noise 10370 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.355022 d | 3562 | 0.541 | 6.298 | 26 | candidate |
| 6.536781 d | 2042 | 1.89 | 5.495 | 17 | alias |
| 4.817199 d | 2067 | 1.01 | 4.998 | 26 | candidate |
| 0.5996519 d | 1108 | 0.491 | 4.94 | 182 | candidate |
| 5.448858 d | 2115 | 1.13 | 4.909 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1103 b subtracted; 51,319 points over 1459.45 d, white noise 200.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.99301 d | 150.2 | 2.39 | 6.237 | 18 | candidate |
| 3.125231 d | 65.01 | 0.627 | 5.823 | 0 |  (0 transits with data) |
| 9.854997 d | 46.82 | 3.4 | 5.707 | 111 | alias |
| 42.23039 d | 126.1 | 2.07 | 5.646 | 25 | candidate |
| 3.978622 d | 31.44 | 2.99 | 5.598 | 267 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

