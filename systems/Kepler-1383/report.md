# Kepler-1383

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273507060 | 9 | 30 min, 10 min, 2 min | 88,051 | 2458683 to 2460559 |
| Kepler | kplr006716545 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1383 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 101 | folded (SNR 10.6) | — | 0.00797 +0.00034 −0.00037 | 89.33 +0.50 −0.66 | 0.187 +0.168 −0.139 | 15.77 +0.61 −0.84 | 6.610 +0.241 −0.211 | 63 +5 −6 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455699.17285 ± 0.00638, P 13.9092760 ± 0.000211 d, 58.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1383 b folded, Kepler](figures/Kepler-1383_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1383 b subtracted; 87,658 points over 1875.84 d, white noise 6889 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.77453 d | 4722 | 7 | 6.718 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 94.58583 d | 5546 | 5.86 | 6.417 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 61.71699 d | 6601 | 3.27 | 6.236 | 3 | candidate |
| 22.89414 d | 4671 | 1.35 | 6.213 | 10 | candidate |
| 82.30072 d | 5106 | 5.49 | 6.201 | 2 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1383 b subtracted; 64,563 points over 1459.45 d, white noise 176.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.9415 d | 48.14 | 6.78 | 7.015 | 61 | candidate |
| 35.89202 d | 109.3 | 1.4 | 5.7 | 31 | candidate |
| 9.0915 d | 53.13 | 1.26 | 5.257 | 80 | candidate |
| 6.841473 d | 39.9 | 1.67 | 5.129 | 190 | candidate |
| 4.364886 d | 32.72 | 1.5 | 5.024 | 291 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

