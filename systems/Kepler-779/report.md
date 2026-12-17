# Kepler-779

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352012126 | 8 | 10 min, 2 min, 3 min | 98,317 | 2459391 to 2460559 |
| Kepler | kplr008351704 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-779 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| Kepler | 193 | folded (SNR 15.4) | — | 0.01871 +0.00097 −0.00101 | 88.26 +0.30 −0.25 | 0.657 +0.076 −0.098 | 21.65 +1.02 −0.92 | 1.945 +0.161 −0.152 | 350 +37 −37 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455693.25151 ± 0.00184, P 7.0971283 ± 0.000031 d, 288 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-779 b folded, Kepler](figures/Kepler-779_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-779 b subtracted; 97,904 points over 1168.56 d, white noise 24600 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.17508 d | 31250 | 0.962 | 7.883 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 54.69381 d | 70600 | 0.448 | 7.821 | 1 |  (1 transit with data) |
| 83.32041 d | 36190 | 1.47 | 7.483 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 53.32415 d | 46690 | 0.817 | 7.06 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 90.65291 d | 42350 | 0.964 | 7.039 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-779 b subtracted; 64,560 points over 1459.45 d, white noise 469.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.2806 d | 118.9 | 0.305 | 5.725 | 0 |  (0 transits with data) |
| 6.169711 d | 205.6 | 0.475 | 5.585 | 0 |  (0 transits with data) |
| 4.335115 d | 185.2 | 0.416 | 5.553 | 0 |  (0 transits with data) |
| 2.519886 d | 141.4 | 0.379 | 5.333 | 0 |  (0 transits with data) |
| 1.21154 d | 92.04 | 0.426 | 5.309 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

