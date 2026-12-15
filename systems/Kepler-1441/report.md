# Kepler-1441

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270704515 | 4 | 2 min | 74,595 | 2460313 to 2460559 |
| Kepler | kplr007534267 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1441 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 9.09) | — | 0.01040 +0.00061 −0.00059 | 89.67 +0.22 −0.29 | 0.269 +0.211 −0.183 | 46.07 +3.63 −3.23 | 6.227 +0.472 −0.405 | 108 +13 −12 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455712.09311 ± 0.00715, P 39.4403748 ± 0.00067 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1441 b folded, Kepler](figures/Kepler-1441_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1441 b subtracted; 74,212 points over 246.333 d, white noise 75710 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.2 d | 43160 | 5.7 | 7.647 | 2 | untested (single event: one transit carries 65% of the SNR²) |
| 57.9 d | 43160 | 5.7 | 7.647 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 73.20428 d | 44670 | 5.25 | 7.598 | 2 | untested (single event: one transit carries 64% of the SNR²) |
| 34.55562 d | 41520 | 5.25 | 7.163 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 69.11123 d | 41050 | 5.25 | 7.095 | 2 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1441 b subtracted; 64,578 points over 1459.45 d, white noise 216.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.39882 d | 147.7 | 1.8 | 6.056 | 27 | alias |
| 3.390809 d | 61.27 | 0.668 | 5.805 | 0 |  (0 transits with data) |
| 3.218267 d | 53.6 | 0.793 | 5.704 | 0 |  (0 transits with data) |
| 30.57427 d | 112.5 | 1.61 | 5.582 | 44 | candidate |
| 16.70514 d | 95.04 | 1.26 | 5.508 | 44 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

