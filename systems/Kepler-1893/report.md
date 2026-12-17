# Kepler-1893

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274022334 | 2 | 2 min | 34,705 | 2460507 to 2460559 |
| Kepler | kplr008709688 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1893 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 320 | folded (SNR 14.2) | — | 0.01275 +0.00054 −0.00056 | 85.49 +0.49 −0.47 | 0.704 +0.044 −0.056 | 8.91 +0.42 −0.36 | 2.615 +0.122 −0.110 | 162 +14 −14 | ok, 300 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 345 transits folded at one period: T0 2455694.06128 ± 0.00224, P 4.1794029 ± 0.0000222 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1893 b folded, Kepler](figures/Kepler-1893_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1893 b subtracted; 34,514 points over 52.6542 d, white noise 27560 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.868865 d | 8574 | 1.07 | 6.096 | 14 | unstable |
| 0.5975276 d | 4697 | 0.497 | 5.663 | 81 | candidate |
| 11.74559 d | 9288 | 2.63 | 5.323 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.792724 d | 7822 | 0.452 | 5.297 | 28 | candidate |
| 0.5519742 d | 4556 | 0.412 | 5.257 | 89 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1893 b subtracted; 64,588 points over 1459.45 d, white noise 366.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.012124 d | 60.44 | 1.81 | 7.313 | 653 | threshold |
| 6.385234 d | 105.3 | 1.43 | 6.334 | 193 | candidate |
| 4.024191 d | 73.18 | 1.56 | 5.805 | 319 | alias |
| 3.192565 d | 62.14 | 1.57 | 5.546 | 402 | candidate |
| 1.006057 d | 42.56 | 0.978 | 5.342 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

