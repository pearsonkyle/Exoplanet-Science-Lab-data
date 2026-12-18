# Kepler-1279

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121465371 | 4 | 2 min | 70,599 | 2460313 to 2460533 |
| Kepler | kplr005175024 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1279 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 14.9) | — | 0.01125 +0.00046 −0.00047 | 87.91 +0.31 −0.28 | 0.698 +0.053 −0.067 | 19.11 +1.16 −1.13 | 6.893 +0.350 −0.344 | 127 +11 −10 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455682.67758 ± 0.00553, P 23.4774401 ± 0.000308 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 13190 m/s, mass < 246.4 M Jup (95%), e held.

![Kepler-1279 b folded, Kepler](figures/Kepler-1279_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1279 b subtracted; 70,185 points over 220.274 d, white noise 11250 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.61854 d | 2924 | 5.04 | 5.703 | 4 | alias |
| 67.93064 d | 7761 | 1.68 | 5.683 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 20.21646 d | 6159 | 1.03 | 5.638 | 5 | candidate |
| 4.337729 d | 3109 | 0.773 | 5.385 | 23 | candidate |
| 10.10422 d | 2159 | 3.27 | 5.299 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1279 b subtracted; 64,569 points over 1459.45 d, white noise 174.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.261347 d | 39.54 | 4.53 | 8.919 | 217 | threshold |
| 12.52273 d | 41.96 | 4.5 | 6.661 | 109 | alias |
| 3.13069 d | 20.54 | 4.42 | 6.493 | 436 | alias (odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (3 and 40 ppm): an eclipsing binary at 6.2614 d?) |
| 5.864844 d | 44.82 | 1.61 | 6.221 | 225 | residue |
| 25.04463 d | 46.78 | 6.17 | 6.219 | 55 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

