# Kepler-889

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26474039 | 12 | 30 min, 10 min, 3 min, 2 min | 137,322 | 2458683 to 2460584 |
| Kepler | kplr012159249 | 17 | 29 min, 59 s | 115,440 | 2454954 to 2456424 |

## Kepler-889 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 80 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 330 | folded (SNR 21.4) | — | 0.00825 +0.00025 −0.00024 | 85.08 +0.52 −0.55 | 0.645 +0.045 −0.053 | 7.49 +0.30 −0.31 | 2.970 +0.114 −0.097 | 68 +4 −4 | ok, not converged, 342 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 369 transits folded at one period: T0 2455689.23928 ± 0.0025, P 3.7444634 ± 0.000022 d, 60.7 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the amplitude is not measured: K < 2248 m/s, mass < 18.74 M Jup (95%), e held.

![Kepler-889 b folded, Kepler](figures/Kepler-889_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-889 b subtracted; 136,575 points over 1900.97 d, white noise 4214 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.58649 d | 29620 | 0.459 | 25.63 | 1 |  (1 transit with data) |
| 51.87515 d | 16240 | 0.407 | 19.97 | 3 | alias (odd/even depths differ by 10.3σ (20986 and 3275 ppm): an eclipsing binary at 103.7503 d?) |
| 92.91504 d | 17250 | 0.494 | 19.82 | 2 | alias |
| 36.88819 d | 15060 | 0.363 | 18.96 | 4 | alias (odd/even depths differ by 3.6σ (6771 and 16293 ppm): an eclipsing binary at 73.7764 d?) |
| 40.32826 d | 13420 | 0.374 | 17.23 | 3 | alias (odd/even depths differ by 13.5σ (832 and 22227 ppm): an eclipsing binary at 80.6565 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-889 b subtracted; 115,140 points over 1470.42 d, white noise 107.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.77978 d | 36.07 | 4.71 | 6.153 | 48 | alias |
| 64.28324 d | 69.25 | 2.9 | 5.909 | 20 | candidate |
| 2.663319 d | 21.62 | 1.19 | 5.766 | 195 | alias |
| 0.8877749 d | 10.75 | 1.15 | 4.893 | 500 | alias |
| 1.935489 d | 15.75 | 1.16 | 4.881 | 251 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

