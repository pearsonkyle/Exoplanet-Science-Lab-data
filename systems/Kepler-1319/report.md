# Kepler-1319

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417676990 | 11 | 30 min, 2 min | 152,673 | 2458683 to 2460559 |
| Kepler | kplr011453592 | 10 | 29 min | 37,456 | 2455372 to 2456424 |

## Kepler-1319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| Kepler | 259 | folded (SNR 44) | — | 0.02575 +0.00081 −0.00072 | 86.43 +0.19 −0.19 | 0.842 +0.018 −0.021 | 13.51 +0.51 −0.46 | 0.959 +0.035 −0.034 | 663 +42 −37 | ok, 208 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 293 transits folded at one period: T0 2455897.08981 ± 0.000768, P 2.8867605 ± 0.00000731 d, 514 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 14950 m/s, mass < 73.33 M Jup (95%), e held.

![Kepler-1319 b folded, Kepler](figures/Kepler-1319_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1319 b subtracted; 151,926 points over 1875.84 d, white noise 7029 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.21567 d | 6381 | 0.832 | 6.884 | 3 | candidate |
| 54.00948 d | 4688 | 1.42 | 6.375 | 3 | candidate |
| 82.8652 d | 5650 | 1.31 | 6.021 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 15.62657 d | 3339 | 0.521 | 5.688 | 11 | candidate |
| 9.749259 d | 1200 | 1.84 | 5.36 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1319 b subtracted; 37,311 points over 1051.49 d, white noise 213.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.35475 d | 304.2 | 1.35 | 6.503 | 5 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 12, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ) |
| 35.62827 d | 153.5 | 2.61 | 6.413 | 21 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 24, 6.9σ; another planet's transit or a gap's edge?)) |
| 44.84985 d | 155.4 | 2.71 | 6.17 | 18 | candidate (one transit deviates (epoch 19, 3.9σ; another planet's transit or a gap's edge?)) |
| 69.7897 d | 301.5 | 1.44 | 6.008 | 9 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?)) |
| 0.7790416 d | 56.17 | 0.355 | 5.939 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

