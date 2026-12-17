# Kepler-1900

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63010445 | 2 | 2 min | 35,529 | 2460507 to 2460559 |
| Kepler | kplr008430964 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1900 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 454 | folded (SNR 9.49) | — | 0.00984 +0.00054 −0.00054 | 88.04 +1.38 −1.78 | 0.234 +0.209 −0.164 | 6.80 +0.43 −0.46 | 3.267 +0.235 −0.279 | 97 +11 −10 | ok, 437 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 483 transits folded at one period: T0 2455695.09557 ± 0.00326, P 2.9861813 ± 0.0000231 d, 93.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1900 b folded, Kepler](figures/Kepler-1900_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1900 b subtracted; 35,351 points over 52.6538 d, white noise 30340 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.69697 d | 24580 | 1.01 | 5.599 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.62098 d | 10960 | 0.537 | 5.458 | 18 | candidate |
| 5.239443 d | 13920 | 0.718 | 5.343 | 8 | alias |
| 1.309905 d | 6860 | 0.569 | 5.038 | 37 | candidate |
| 0.754136 d | 5388 | 0.497 | 4.864 | 65 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1900 b subtracted; 64,578 points over 1459.45 d, white noise 450.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9849769 d | 91.03 | 0.422 | 6.069 | 0 |  (0 transits with data) |
| 1.969958 d | 115.6 | 0.476 | 5.802 | 0 |  (0 transits with data) |
| 1.583258 d | 162.1 | 0.186 | 5.657 | 0 |  (0 transits with data) |
| 8.442645 d | 149.7 | 1.01 | 5.379 | 10 | candidate |
| 4.209993 d | 99.78 | 1.07 | 5.164 | 48 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

