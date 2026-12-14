# Kepler-1077

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159574927 | 2 | 2 min | 36,178 | 2460507 to 2460559 |
| Kepler | kplr006774880 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1077 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 23.1) | — | 0.02337 +0.00112 −0.00115 | 89.12 +0.32 −0.29 | 0.706 +0.095 −0.176 | 46.01 +9.25 −7.04 | 4.212 +0.134 −0.103 | 546 +53 −52 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455688.56265 ± 0.00357, P 34.3510104 ± 0.000291 d, 465 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1077 b folded, Kepler](figures/Kepler-1077_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1077 b subtracted; 36,013 points over 52.6509 d, white noise 22650 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.325106 d | 13730 | 0.311 | 6.064 | 15 | candidate |
| 13.16252 d | 15980 | 1.09 | 5.855 | 3 | candidate |
| 14.58382 d | 16080 | 0.892 | 5.439 | 3 | candidate |
| 6.903109 d | 8747 | 1.5 | 5.424 | 6 | alias |
| 7.915605 d | 6922 | 1.99 | 5.335 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1077 b subtracted; 64,558 points over 1459.45 d, white noise 311.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.40196 d | 103.5 | 2.49 | 5.5 | 71 | candidate |
| 4.805488 d | 100.9 | 0.642 | 5.399 | 0 |  (0 transits with data) |
| 0.9755559 d | 58.29 | 0.39 | 5.389 | 0 |  (0 transits with data) |
| 31.13598 d | 146.3 | 1.93 | 5.305 | 42 | unstable |
| 8.643497 d | 91.82 | 1.37 | 5.286 | 115 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

