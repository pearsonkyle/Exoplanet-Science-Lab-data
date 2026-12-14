# Kepler-1234

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399956098 | 5 | 2 min | 76,336 | 2460313 to 2460559 |
| Kepler | kplr012453581 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1234 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 112 | folded (SNR 13.2) | — | 0.02249 +0.00113 −0.00112 | 88.84 +0.28 −0.22 | 0.546 +0.088 −0.119 | 26.98 +1.21 −1.08 | 2.935 +0.158 −0.183 | 506 +52 −49 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455697.90768 ± 0.00344, P 11.9401910 ± 0.0000974 d, 499 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1234 b folded, Kepler](figures/Kepler-1234_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1234 b subtracted; 75,864 points over 246.343 d, white noise 63640 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.76003 d | 25760 | 2.93 | 5.608 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 9.590919 d | 16930 | 1.86 | 5.519 | 11 | candidate |
| 11.1067 d | 13640 | 2.61 | 5.186 | 10 | unstable |
| 6.943412 d | 16850 | 1.09 | 5.177 | 16 | candidate (single event: one transit carries 50% of the SNR²) |
| 14.18363 d | 31840 | 0.753 | 5.103 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1234 b subtracted; 64,618 points over 1459.45 d, white noise 849.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.726436 d | 400.4 | 0.418 | 5.969 | 0 |  (0 transits with data) |
| 2.462327 d | 206.8 | 0.553 | 5.494 | 0 |  (0 transits with data) |
| 9.525216 d | 256.6 | 1.36 | 5.463 | 105 | candidate |
| 3.525577 d | 260.2 | 0.473 | 5.355 | 0 |  (0 transits with data) |
| 1.641575 d | 151.7 | 0.636 | 5.265 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

