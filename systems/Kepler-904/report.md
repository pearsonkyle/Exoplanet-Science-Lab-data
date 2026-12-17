# Kepler-904

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121789066 | 4 | 2 min | 70,999 | 2460313 to 2460533 |
| Kepler | kplr005177104 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-904 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 443 | folded (SNR 28.4) | — | 0.01153 +0.00023 −0.00023 | 89.12 +0.63 −0.89 | 0.119 +0.120 −0.085 | 7.82 +0.21 −0.20 | 2.960 +0.058 −0.074 | 133 +5 −5 | ok, 426 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 477 transits folded at one period: T0 2455694.69733 ± 0.00245, P 3.0216949 ± 0.0000176 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-904 b folded, Kepler](figures/Kepler-904_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-904 b subtracted; 70,613 points over 220.275 d, white noise 15730 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.66816 d | 5219 | 3.74 | 7.577 | 6 | candidate |
| 72.78462 d | 9201 | 3.19 | 6.69 | 2 | untested (single event: one transit carries 59% of the SNR²) |
| 6.60803 d | 3269 | 2.71 | 6.495 | 17 | candidate |
| 9.960125 d | 3615 | 2.53 | 5.698 | 11 | candidate |
| 1.923738 d | 2018 | 1.59 | 5.443 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-904 b subtracted; 64,585 points over 1459.45 d, white noise 220 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.890218 d | 61.05 | 0.433 | 6.146 | 0 |  (0 transits with data) |
| 1.483304 d | 60.99 | 0.309 | 5.809 | 0 |  (0 transits with data) |
| 7.311827 d | 41.12 | 2.8 | 5.351 | 183 | candidate |
| 1.80045 d | 40.48 | 0.658 | 5.155 | 0 |  (0 transits with data) |
| 2.075137 d | 48.23 | 0.526 | 5.112 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

