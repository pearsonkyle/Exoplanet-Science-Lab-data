# Kepler-1355

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48354835 | 4 | 2 min | 62,779 | 2460340 to 2460559 |
| Kepler | kplr011283615 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1355 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 827 | folded (SNR 17.8) | — | 0.01559 +0.00065 −0.00068 | 84.78 +1.34 −1.01 | 0.545 +0.085 −0.123 | 6.01 +0.28 −0.27 | 1.422 +0.070 −0.080 | 243 +21 −21 | ok, 823 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 874 transits folded at one period: T0 2455694.79805 ± 0.00127, P 1.2895856 ± 0.00000387 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1355 b folded, Kepler](figures/Kepler-1355_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1355 b subtracted; 62,409 points over 219.425 d, white noise 29730 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5713993 d | 2350 | 2.51 | 7.76 | 155 | threshold |
| 1.143399 d | 1698 | 6.13 | 6.379 | 80 | candidate |
| 1.715555 d | 5302 | 0.832 | 5.681 | 50 | candidate |
| 41.22345 d | 12950 | 2.04 | 5.625 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 11.43966 d | 9492 | 1.52 | 5.622 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1355 b subtracted; 51,344 points over 1459.45 d, white noise 552.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.91384 d | 387.8 | 1.77 | 7.243 | 37 | threshold |
| 78.3024 d | 438.3 | 2.44 | 5.931 | 14 | candidate |
| 0.8179737 d | 98.95 | 0.437 | 5.435 | 0 |  (0 transits with data) |
| 0.9798584 d | 128.7 | 0.302 | 5.344 | 0 |  (0 transits with data) |
| 6.19591 d | 79.41 | 4.56 | 5.122 | 174 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

