# Kepler-1182

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272270522 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr008042453 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1182 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.65) | — | — | — | — | — | — | — | not run |
| Kepler | 124 | folded (SNR 16.9) | — | 0.01653 +0.00100 −0.00090 | 88.63 +0.82 −0.94 | 0.514 +0.201 −0.278 | 20.91 +3.08 −3.23 | 3.449 +0.455 −0.178 | 273 +34 −29 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455694.01111 ± 0.00281, P 11.1739208 ± 0.0000744 d, 260 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1182 b folded, Kepler](figures/Kepler-1182_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1182 b subtracted; 36,399 points over 52.654 d, white noise 31020 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.116602 d | 13220 | 0.784 | 5.658 | 10 | candidate |
| 0.8269675 d | 4874 | 0.889 | 5.481 | 61 | candidate |
| 1.606237 d | 7534 | 0.653 | 5.256 | 32 | candidate |
| 7.851517 d | 9728 | 1.87 | 5.108 | 6 | candidate |
| 5.567797 d | 7157 | 2.43 | 5.104 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1182 b subtracted; 64,573 points over 1459.45 d, white noise 388.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.09449 d | 141.5 | 1.11 | 5.556 | 13 | candidate |
| 10.41299 d | 143 | 1.03 | 5.35 | 9 | unstable |
| 10.558 d | 139 | 1.02 | 5.136 | 14 | unstable |
| 2.67142 d | 71.74 | 0.948 | 5.098 | 0 |  (0 transits with data) |
| 3.927883 d | 95.09 | 0.806 | 5.094 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

