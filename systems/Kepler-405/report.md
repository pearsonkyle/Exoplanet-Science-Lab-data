# Kepler-405

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137150544 | 1 | 2 min | 16,812 | 2460313 to 2460340 |
| Kepler | kplr003234843 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-405 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 15.9) | — | 0.02156 +0.00072 −0.00069 | 89.46 +0.34 −0.39 | 0.220 +0.147 −0.139 | 23.25 +0.90 −0.91 | 3.440 +0.124 −0.107 | 465 +31 −29 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455801.72076 ± 0.00292, P 10.6136476 ± 0.0000866 d, 462 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-405 b folded, Kepler](figures/Kepler-405_b_kepler_fold.svg)

## Kepler-405 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 15.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455800.02340 ± 0.00278, P 29.7270404 ± 0.000231 d, 808 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-405 b, Kepler-405 c subtracted; 16,706 points over 26.6623 d, white noise 59630 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.531488 d | 20830 | 0.833 | 5.571 | 15 | candidate |
| 5.067583 d | 28790 | 1.24 | 5.46 | 5 | candidate |
| 4.841358 d | 31320 | 0.717 | 4.913 | 6 | candidate |
| 8.740594 d | 37060 | 0.99 | 4.831 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 2.747156 d | 22940 | 0.86 | 4.83 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-405 b, Kepler-405 c subtracted; 54,795 points over 1238.54 d, white noise 713.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.903472 d | 231.4 | 0.651 | 5.764 | 0 |  (0 transits with data) |
| 4.848721 d | 223.3 | 0.848 | 5.67 | 0 |  (0 transits with data) |
| 2.278709 d | 175.8 | 0.558 | 5.316 | 0 |  (0 transits with data) |
| 2.068472 d | 187.4 | 0.423 | 5.172 | 0 |  (0 transits with data) |
| 5.914608 d | 198.9 | 1.07 | 5.147 | 31 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

