# Kepler-713

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271762145 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007458762 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-713 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 44) | — | 0.02474 +0.00056 −0.00061 | 87.08 +0.28 −0.31 | 0.746 +0.033 −0.037 | 14.66 +0.83 −0.81 | 2.716 +0.053 −0.051 | 612 +28 −30 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455697.58209 ± 0.0021, P 7.4110992 ± 0.000037 d, 533 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-713 b folded, Kepler](figures/Kepler-713_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-713 b subtracted; 36,400 points over 52.6539 d, white noise 22720 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.143417 d | 9797 | 0.704 | 5.338 | 9 | candidate |
| 0.5801942 d | 4652 | 0.326 | 5.302 | 86 | candidate |
| 3.071831 d | 7133 | 0.658 | 5.161 | 17 | alias |
| 2.56144 d | 5811 | 0.866 | 5.027 | 19 | candidate |
| 2.47143 d | 6066 | 0.724 | 4.983 | 20 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-713 b subtracted; 64,568 points over 1459.45 d, white noise 321.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.19081 d | 181.2 | 2.82 | 5.659 | 22 | candidate |
| 1.937553 d | 52.04 | 0.889 | 5.085 | 0 |  (0 transits with data) |
| 1.053151 d | 57.61 | 0.393 | 5.062 | 0 |  (0 transits with data) |
| 1.839178 d | 64.53 | 0.515 | 4.965 | 0 |  (0 transits with data) |
| 6.678151 d | 74.38 | 1.41 | 4.959 | 168 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

