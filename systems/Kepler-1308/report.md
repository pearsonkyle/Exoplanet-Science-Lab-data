# Kepler-1308

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120693011 | 7 | 30 min, 2 min | 108,610 | 2458683 to 2460533 |
| Kepler | kplr003426367 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1308 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 626 | folded (SNR 20.3) | — | 0.01577 +0.00061 −0.00057 | 85.14 +0.44 −0.48 | 0.803 +0.035 −0.038 | 9.46 +0.53 −0.52 | 1.060 +0.056 −0.054 | 249 +20 −18 | ok, 618 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 684 transits folded at one period: T0 2455694.41793 ± 0.000933, P 2.1043412 ± 0.00000466 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 41260 m/s, mass < 161 M Jup (95%), e held.

![Kepler-1308 b folded, Kepler](figures/Kepler-1308_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1308 b subtracted; 108,188 points over 1849.77 d, white noise 11040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.77626 d | 11230 | 0.513 | 7.737 | 4 | candidate |
| 63.5526 d | 14220 | 0.508 | 7.682 | 2 | alias |
| 74.89515 d | 8111 | 1.42 | 6.96 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 33.48918 d | 8112 | 0.852 | 6.482 | 4 | candidate |
| 6.999815 d | 4944 | 0.29 | 5.726 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1308 b subtracted; 64,581 points over 1459.45 d, white noise 308.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.15253 d | 297.1 | 2.38 | 6.705 | 13 | candidate |
| 42.55885 d | 186.3 | 2.39 | 6.279 | 30 | candidate |
| 1.848848 d | 69.09 | 0.585 | 5.561 | 0 |  (0 transits with data) |
| 1.38278 d | 88.95 | 0.265 | 5.547 | 0 |  (0 transits with data) |
| 0.6334349 d | 85.7 | 0.16 | 5.407 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

