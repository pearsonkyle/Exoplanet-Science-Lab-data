# Kepler-639

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137409501 | 9 | 30 min, 10 min, 2 min | 89,304 | 2458683 to 2460559 |
| Kepler | kplr006365156 | 17 | 29 min, 59 s | 99,687 | 2454954 to 2456424 |

## Kepler-639 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 60.5) | — | 0.01472 +0.00021 −0.00020 | 89.27 +0.47 −0.58 | 0.168 +0.124 −0.108 | 13.12 +0.22 −0.36 | 5.945 +0.056 −0.063 | 217 +6 −6 | ok, 122 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 134 transits folded at one period: T0 2455688.05452 ± 0.00508, P 10.2141982 ± 0.000122 d, 233 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-639 b folded, Kepler](figures/Kepler-639_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-639 b subtracted; 88,857 points over 1875.84 d, white noise 3642 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.80209 d | 5671 | 1.68 | 6.706 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 67.34065 d | 3349 | 2.59 | 6.674 | 4 | candidate |
| 82.30824 d | 3861 | 2.59 | 6.568 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 44.93886 d | 1838 | 3.97 | 6.329 | 7 | candidate (single event: one transit carries 53% of the SNR²) |
| 84.17843 d | 2867 | 3.95 | 6.139 | 3 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-639 b subtracted; 99,380 points over 1470.42 d, white noise 128.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.10542 d | 84.93 | 0.564 | 5.922 | 2 | candidate |
| 4.760259 d | 33.83 | 1.21 | 5.876 | 111 | candidate |
| 42.47139 d | 132 | 0.618 | 5.687 | 0 |  (0 transits with data) |
| 6.948287 d | 35.89 | 1.43 | 5.597 | 156 | candidate |
| 2.345892 d | 33.63 | 0.445 | 5.094 | 12 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

