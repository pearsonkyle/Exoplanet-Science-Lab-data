# Kepler-1888

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122066892 | 9 | 30 min, 2 min, 10 min | 117,599 | 2458683 to 2460559 |
| Kepler | kplr006356692 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1888 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 15.2) | — | 0.00682 +0.00024 −0.00021 | 86.90 +0.26 −0.26 | 0.692 +0.032 −0.036 | 12.80 +0.50 −0.49 | 4.982 +0.093 −0.095 | 46 +3 −3 | ok, 120 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455692.23605 ± 0.00453, P 11.3916806 ± 0.000122 d, 39 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1888 b folded, Kepler](figures/Kepler-1888_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1888 b subtracted; 117,061 points over 1875.82 d, white noise 2271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.53588 d | 2137 | 1.19 | 6.794 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 72.21771 d | 1063 | 3.31 | 6.514 | 3 | candidate |
| 77.58456 d | 989.9 | 2.13 | 6.188 | 5 | candidate |
| 90.94408 d | 900.3 | 3.58 | 5.719 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 68.39341 d | 855.1 | 3.58 | 5.2 | 4 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1888 b subtracted; 65,090 points over 1470.42 d, white noise 73.19 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.57349 d | 31 | 4.12 | 6.25 | 42 | candidate |
| 4.730559 d | 17.38 | 1.55 | 5.63 | 278 | candidate |
| 9.149577 d | 23.42 | 1.58 | 5.594 | 147 | candidate |
| 3.371107 d | 15.77 | 1.25 | 5.516 | 218 | candidate |
| 1.182632 d | 8.926 | 1.36 | 5.467 | 851 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

