# Kepler-1083

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164458639 | 3 | 2 min | 45,923 | 2460313 to 2460559 |
| Kepler | kplr008866137 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1083 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 21.8) | — | 0.02981 +0.00113 −0.00120 | 89.35 +0.12 −0.10 | 0.604 +0.069 −0.095 | 53.22 +2.83 −2.50 | 3.973 +0.238 −0.144 | 888 +69 −70 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455690.36714 ± 0.00332, P 33.4176022 ± 0.000263 d, 866 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1083 b folded, Kepler](figures/Kepler-1083_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1083 b subtracted; 45,645 points over 246.346 d, white noise 39820 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.19402 d | 23540 | 3.55 | 6.625 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 18.12906 d | 24340 | 3.35 | 6.616 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 39.87589 d | 24720 | 2.51 | 6.253 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 13.59842 d | 16870 | 3.58 | 6.246 | 3 | alias (single event: one transit carries 66% of the SNR²) |
| 10.81692 d | 20650 | 1.15 | 6.197 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1083 b subtracted; 64,571 points over 1459.45 d, white noise 592.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.007397 d | 259.5 | 0.711 | 5.776 | 0 |  (0 transits with data) |
| 13.41499 d | 365.6 | 0.53 | 5.623 | 0 |  (0 transits with data) |
| 0.7819646 d | 140.3 | 0.185 | 5.378 | 0 |  (0 transits with data) |
| 7.942993 d | 166.5 | 1.28 | 5.31 | 102 | candidate |
| 9.96817 d | 192.1 | 1.17 | 5.156 | 50 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

