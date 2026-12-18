# Kepler-1296

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137410211 | 4 | 2 min | 73,097 | 2460313 to 2460559 |
| Kepler | kplr006124512 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1296 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 9.55) | — | 0.00990 +0.00056 −0.00054 | 84.24 +0.53 −0.44 | 0.804 +0.028 −0.041 | 8.02 +0.43 −0.38 | 4.936 +0.255 −0.243 | 98 +11 −10 | ok, 161 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 173 transits folded at one period: T0 2455696.82167 ± 0.0053, P 8.3839953 ± 0.000106 d, 72.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 68810 m/s, mass < 1039 M Jup (95%), e held.

![Kepler-1296 b folded, Kepler](figures/Kepler-1296_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1296 b subtracted; 72,727 points over 246.344 d, white noise 17930 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.936932 d | 1981 | 3.31 | 5.614 | 37 | candidate |
| 4.086882 d | 6291 | 0.45 | 5.577 | 24 | candidate |
| 1.091918 d | 3479 | 0.336 | 5.281 | 95 | candidate |
| 1.907592 d | 3773 | 0.491 | 5.247 | 55 | candidate |
| 6.812201 d | 5532 | 0.748 | 5.15 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1296 b subtracted; 64,609 points over 1459.45 d, white noise 274 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.1405 d | 90.39 | 2.02 | 6.114 | 101 | candidate |
| 12.44579 d | 129 | 0.914 | 6.106 | 0 |  (0 transits with data) |
| 12.77751 d | 111.5 | 1.23 | 5.989 | 49 | candidate |
| 4.424932 d | 95.6 | 0.55 | 5.792 | 0 |  (0 transits with data) |
| 1.293542 d | 95.32 | 0.153 | 5.658 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

