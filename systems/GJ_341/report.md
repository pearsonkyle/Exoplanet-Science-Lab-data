# GJ 341

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 359271092 | 7 | 2 min | 119,066 | 2458544 to 2460747 |

## GJ 341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 19.9) | — | 0.01610 +0.00040 −0.00043 | 88.56 +0.21 −0.19 | 0.561 +0.049 −0.066 | 22.25 +0.89 −0.92 | 2.204 +0.058 −0.040 | 259 +13 −14 | ok, 23 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2459642.73115 ± 0.00198, P 7.5768700 ± 0.0000236 d, 233 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (137 velocities: HARPS pre-2015, 56; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 14; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 67; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 0.8379 m/s, mass < 0.004771 M Jup (95%), e 0.182 +0.179 −0.111 (consistent with zero: under 0.515 at 95%).

![GJ 341 b folded, TESS](figures/GJ_341_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 341 b subtracted; 118,577 points over 2202.79 d, white noise 366.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Listed: 2.426607 d (78.51 ppm, SNR 8.965, 69 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.426607 d | 78.51 | 1.32 | 8.965 | 69 | threshold |
| 87.8275 d | 367.7 | 1.4 | 7.307 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.853211 d | 83.99 | 1.33 | 6.828 | 35 | alias |
| 24.09826 d | 143.5 | 1.45 | 5.798 | 8 | candidate (one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 7.09357 d | 108.8 | 0.815 | 5.293 | 20 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)
