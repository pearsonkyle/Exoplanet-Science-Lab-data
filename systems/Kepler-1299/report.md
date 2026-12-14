# Kepler-1299

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120762000 | 2 | 2 min | 34,422 | 2460480 to 2460533 |
| Kepler | kplr001995519 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1299 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.14) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 14.3) | — | 0.02559 +0.00098 −0.00098 | 88.85 +0.22 −0.21 | 0.621 +0.066 −0.089 | 31.03 +2.15 −2.09 | 4.014 +0.109 −0.103 | 655 +51 −49 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455693.19357 ± 0.0035, P 19.9401803 ± 0.000166 d, 574 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1299 b folded, Kepler](figures/Kepler-1299_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1299 b subtracted; 34,214 points over 53.2487 d, white noise 46570 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6384383 d | 29800 | 1.58 | 11.48 | 78 | threshold (secondary eclipse at phase 0.740, 101% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |
| 0.7979064 d | 31020 | 1.64 | 10.88 | 61 | threshold (secondary eclipse at phase 0.616, 93% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 12.60564 d | 28190 | 5.68 | 9.713 | 5 | threshold (inconsistent depths: χ²/dof 8.8) |
| 1.117344 d | 29590 | 1.84 | 9.508 | 44 | threshold (secondary eclipse at phase 0.858, 98% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 0.9575478 d | 29710 | 1.56 | 9.333 | 52 | threshold (secondary eclipse at phase 0.170, 105% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1299 b subtracted; 64,599 points over 1459.45 d, white noise 828.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.444733 d | 367 | 0.507 | 5.811 | 0 |  (0 transits with data) |
| 11.84294 d | 366.3 | 0.817 | 5.454 | 0 |  (0 transits with data) |
| 3.229418 d | 278.8 | 0.402 | 5.437 | 0 |  (0 transits with data) |
| 12.46944 d | 337.9 | 0.978 | 5.349 | 0 |  (0 transits with data) |
| 2.873916 d | 185 | 0.71 | 5.195 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

