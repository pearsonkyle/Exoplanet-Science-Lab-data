# Kepler-1233

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273131021 | 2 | 2 min | 32,278 | 2460507 to 2460559 |
| Kepler | kplr009845898 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1233 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 12.1) | — | 0.01702 +0.00113 −0.00094 | 89.36 +0.44 −0.48 | 0.534 +0.208 −0.335 | 47.02 +7.04 −9.61 | 6.344 +0.397 −0.356 | 290 +40 −31 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455675.30506 ± 0.00544, P 45.1261141 ± 0.000583 d, 272 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1233 b folded, Kepler](figures/Kepler-1233_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1233 b subtracted; 32,098 points over 52.6542 d, white noise 39530 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5114441 d | 162400 | 0.592 | 20.02 | 89 | threshold (secondary eclipse at phase 0.779, 100% of the transit's depth (SNR 19.9): a companion that bright is a star (eclipsing binary)) |
| 0.5682613 d | 165500 | 0.589 | 18.99 | 78 | threshold (secondary eclipse at phase 0.799, 100% of the transit's depth (SNR 18.9): a companion that bright is a star (eclipsing binary)) |
| 0.6251014 d | 169500 | 0.559 | 18.32 | 73 | threshold (secondary eclipse at phase 0.727, 98% of the transit's depth (SNR 18.0): a companion that bright is a star (eclipsing binary)) |
| 1.079655 d | 17710 | 3.73 | 12.27 | 44 | threshold (secondary eclipse at phase 0.264, 95% of the transit's depth (SNR 11.4): a companion that bright is a star (eclipsing binary)) |
| 2.045639 d | 19880 | 3.6 | 8.473 | 24 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 13, 9.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1233 b subtracted; 51,567 points over 1459.45 d, white noise 328.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5114409 d | 145.8 | 0.592 | 19.49 | 0 | threshold (0 transits with data) |
| 0.568269 d | 139.8 | 0.613 | 18.03 | 0 | threshold (0 transits with data) |
| 0.625095 d | 149.7 | 0.537 | 17.25 | 0 | threshold (0 transits with data) |
| 0.681923 d | 145.1 | 0.574 | 16.52 | 0 | threshold (0 transits with data) |
| 0.7387524 d | 152.3 | 0.541 | 16.17 | 0 | threshold (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

