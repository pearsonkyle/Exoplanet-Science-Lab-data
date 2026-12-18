# Kepler-926

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394174412 | 4 | 2 min | 70,649 | 2460313 to 2460559 |
| Kepler | kplr005526717 | 18 | 29 min, 59 s | 163,741 | 2454965 to 2456424 |

## Kepler-926 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 25.6) | — | 0.02588 +0.00126 −0.00113 | 89.17 +0.20 −0.15 | 0.889 +0.032 −0.066 | 61.23 +13.54 −7.75 | 3.310 +0.109 −0.104 | 670 +67 −57 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455688.05016 ± 0.0027, P 52.0690715 ± 0.000334 d, 499 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the amplitude is not measured: K < 38990 m/s, mass < 1190 M Jup (95%), e held.

![Kepler-926 b folded, Kepler](figures/Kepler-926_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-926 b subtracted; 70,264 points over 246.344 d, white noise 12510 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.22004 d | 5854 | 0.881 | 6.24 | 9 | candidate |
| 13.48603 d | 4303 | 1.82 | 5.882 | 8 | candidate |
| 16.73659 d | 7911 | 0.543 | 5.715 | 7 | candidate |
| 30.95767 d | 4308 | 3.7 | 5.472 | 3 | candidate |
| 41.02674 d | 5521 | 2.82 | 5.096 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-926 b subtracted; 163,141 points over 1459.45 d, white noise 214.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.4475 d | 146 | 0.662 | 6.696 | 4 | alias |
| 40.3827 d | 155.1 | 1.23 | 6.253 | 18 | candidate |
| 8.76689 d | 65.82 | 1.48 | 5.888 | 141 | alias |
| 29.14804 d | 116.1 | 1.53 | 5.81 | 42 | alias |
| 7.907014 d | 68.9 | 1.21 | 5.773 | 76 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

