# Kepler-790

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121020728 | 2 | 2 min | 34,543 | 2460480 to 2460533 |
| Kepler | kplr003732821 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-790 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 27.6) | — | 0.02682 +0.00081 −0.00077 | 88.49 +0.13 −0.12 | 0.753 +0.031 −0.036 | 28.67 +1.30 −1.22 | 2.557 +0.076 −0.078 | 719 +44 −41 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455689.53329 ± 0.00205, P 13.7347755 ± 0.0000667 d, 596 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-790 b folded, Kepler](figures/Kepler-790_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-790 b subtracted; 34,337 points over 53.2488 d, white noise 30610 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.318999 d | 13200 | 1.27 | 5.256 | 6 | candidate |
| 8.466034 d | 13380 | 0.926 | 5.231 | 7 | candidate |
| 12.47547 d | 12040 | 1.79 | 5.055 | 4 | unstable (single event: one transit carries 53% of the SNR²) |
| 4.161806 d | 11860 | 0.572 | 5.026 | 13 | candidate |
| 7.34054 d | 14550 | 0.813 | 5.007 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-790 b subtracted; 64,569 points over 1459.45 d, white noise 410.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.285603 d | 136.1 | 0.838 | 5.498 | 0 |  (0 transits with data) |
| 3.025993 d | 118.9 | 0.514 | 5.419 | 0 |  (0 transits with data) |
| 4.711756 d | 124.8 | 0.702 | 5.331 | 0 |  (0 transits with data) |
| 3.86462 d | 86.29 | 1.11 | 5.182 | 96 | alias |
| 0.6599871 d | 70.9 | 0.282 | 5.125 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

