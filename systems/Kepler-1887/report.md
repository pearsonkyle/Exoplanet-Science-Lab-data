# Kepler-1887

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158844032 | 1 | 2 min | 18,137 | 2460533 to 2460559 |
| Kepler | kplr008617363 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1887 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.46) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 15.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455695.36014 ± 0.00137, P 19.9475559 ± 0.000065 d, 794 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1887 b subtracted; 18,061 points over 25.8106 d, white noise 60370 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.095458 d | 40830 | 0.536 | 5.27 | 5 | candidate |
| 4.216146 d | 52110 | 0.32 | 5.224 | 5 | candidate |
| 4.657266 d | 25550 | 1.04 | 5.084 | 6 | candidate |
| 3.125725 d | 21890 | 1.38 | 5.053 | 8 | candidate |
| 0.8740415 d | 19210 | 0.398 | 4.996 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1887 b subtracted; 64,587 points over 1459.45 d, white noise 655.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.800952 d | 220.9 | 0.671 | 5.785 | 0 |  (0 transits with data) |
| 4.000896 d | 228.5 | 0.495 | 5.534 | 0 |  (0 transits with data) |
| 2.425476 d | 143 | 0.712 | 5.417 | 0 |  (0 transits with data) |
| 13.16739 d | 233.3 | 1.36 | 5.345 | 78 | alias |
| 3.156815 d | 146.9 | 0.837 | 5.289 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

