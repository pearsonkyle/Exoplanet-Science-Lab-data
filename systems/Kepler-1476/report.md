# Kepler-1476

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164727404 | 2 | 2 min | 29,780 | 2460480 to 2460533 |
| Kepler | kplr008081239 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1476 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 134 | folded (SNR 12.7) | — | 0.01609 +0.00067 −0.00069 | 88.39 +0.22 −0.20 | 0.672 +0.048 −0.060 | 23.97 +1.34 −1.26 | 2.509 +0.078 −0.066 | 259 +22 −22 | ok, 131 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455696.40807 ± 0.00218, P 10.3585847 ± 0.0000536 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1476 b folded, Kepler](figures/Kepler-1476_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1476 b subtracted; 29,575 points over 53.2487 d, white noise 29780 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.134929 d | 10890 | 0.269 | 5.717 | 39 | candidate |
| 8.260796 d | 10870 | 1.8 | 5.602 | 6 | candidate |
| 4.450465 d | 16600 | 0.473 | 5.597 | 9 | candidate |
| 4.908609 d | 11220 | 1.08 | 5.257 | 8 | candidate |
| 6.961883 d | 14430 | 0.838 | 5.143 | 6 | alias (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1476 b subtracted; 64,580 points over 1459.45 d, white noise 403.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.84875 d | 189.1 | 1.64 | 5.839 | 58 | candidate |
| 5.572582 d | 128.7 | 0.845 | 5.685 | 0 |  (0 transits with data) |
| 6.181713 d | 128.4 | 0.876 | 5.501 | 0 |  (0 transits with data) |
| 0.7997807 d | 71.76 | 0.35 | 5.41 | 0 |  (0 transits with data) |
| 9.186729 d | 132.3 | 1.18 | 5.388 | 56 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

