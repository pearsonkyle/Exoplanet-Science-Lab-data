# Kepler-882

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271158747 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr007691260 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-882 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 341 | folded (SNR 24.4) | — | 0.01395 +0.00037 −0.00045 | 86.28 +0.25 −0.27 | 0.784 +0.028 −0.033 | 12.06 +0.44 −0.49 | 1.630 +0.076 −0.069 | 195 +11 −12 | ok, 341 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 362 transits folded at one period: T0 2455693.19702 ± 0.00148, P 3.9895314 ± 0.000014 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the amplitude is not measured: K < 22400 m/s, mass < 181.2 M Jup (95%), e held.

![Kepler-882 b folded, Kepler](figures/Kepler-882_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-882 b subtracted; 74,313 points over 246.344 d, white noise 9981 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.82108 d | 5070 | 1.45 | 5.683 | 4 | candidate |
| 0.5767817 d | 1245 | 0.444 | 5.097 | 179 | candidate |
| 0.5148679 d | 1183 | 0.361 | 4.592 | 198 | candidate |
| 0.8331911 d | 1686 | 0.275 | 4.575 | 127 | candidate |
| 2.85134 d | 1549 | 1.06 | 4.565 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-882 b subtracted; 64,583 points over 1459.45 d, white noise 188.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.33978 d | 67.95 | 2.26 | 6.087 | 79 | candidate |
| 3.401151 d | 57.57 | 0.567 | 5.708 | 0 |  (0 transits with data) |
| 3.05458 d | 45.06 | 0.767 | 5.545 | 0 |  (0 transits with data) |
| 3.685646 d | 28.41 | 2.33 | 5.527 | 366 | alias |
| 2.019926 d | 46.69 | 0.47 | 5.454 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

