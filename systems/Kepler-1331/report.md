# Kepler-1331

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169083837 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005980208 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1331 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 1663 | folded (SNR 23.8) | — | 0.01367 +0.00058 −0.00060 | 82.97 +1.34 −1.18 | 0.610 +0.070 −0.098 | 4.97 +0.25 −0.25 | 0.998 +0.054 −0.051 | 187 +16 −16 | ok, 1396 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1809 transits folded at one period: T0 2455694.47824 ± 0.000743, P 0.7891592 ± 0.00000139 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1331 b folded, Kepler](figures/Kepler-1331_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1331 b subtracted; 36,396 points over 52.654 d, white noise 25440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.20076 d | 21410 | 0.655 | 5.674 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 0.6774899 d | 5518 | 0.336 | 5.098 | 73 | candidate |
| 2.054993 d | 6538 | 0.643 | 4.892 | 25 | candidate |
| 0.6851311 d | 5827 | 0.267 | 4.868 | 75 | alias |
| 1.723216 d | 5769 | 0.716 | 4.819 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1331 b subtracted; 64,560 points over 1459.45 d, white noise 360.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.74965 d | 241.2 | 0.657 | 6.319 | 0 |  (0 transits with data) |
| 0.5744437 d | 63.04 | 0.271 | 5.426 | 0 |  (0 transits with data) |
| 3.309673 d | 53.67 | 2.09 | 5.153 | 402 | alias |
| 0.7932198 d | 49.17 | 0.471 | 4.756 | 0 |  (0 transits with data) |
| 0.7092363 d | 52.02 | 0.37 | 4.703 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

