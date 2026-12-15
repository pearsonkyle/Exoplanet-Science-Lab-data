# Kepler-1748

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158112888 | 2 | 2 min | 29,743 | 2460480 to 2460559 |
| Kepler | kplr009269281 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1748 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 196 | folded (SNR 34.4) | — | 0.02763 +0.00083 −0.00094 | 87.72 +0.43 −0.38 | 0.637 +0.063 −0.083 | 16.02 +1.19 −1.02 | 2.245 +0.050 −0.059 | 763 +47 −51 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 212 transits folded at one period: T0 2455805.28369 ± 0.00175, P 5.8234589 ± 0.0000286 d, 750 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1748 b folded, Kepler](figures/Kepler-1748_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1748 b subtracted; 29,581 points over 79.3178 d, white noise 50450 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.68071 d | 28390 | 1.56 | 5.724 | 3 | candidate |
| 3.859464 d | 22460 | 0.688 | 5.255 | 10 | alias |
| 14.37334 d | 18470 | 2.13 | 5.224 | 4 | candidate |
| 13.07597 d | 22420 | 1.62 | 4.913 | 4 | candidate |
| 2.123514 d | 11120 | 1.15 | 4.844 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1748 b subtracted; 54,781 points over 1238.54 d, white noise 536.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.125866 d | 154.9 | 0.83 | 5.447 | 0 |  (0 transits with data) |
| 1.668544 d | 140.4 | 0.402 | 5.439 | 0 |  (0 transits with data) |
| 2.035456 d | 129.4 | 0.557 | 5.313 | 0 |  (0 transits with data) |
| 4.644454 d | 188.1 | 0.573 | 5.165 | 0 |  (0 transits with data) |
| 4.581313 d | 140.1 | 0.971 | 5.11 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

