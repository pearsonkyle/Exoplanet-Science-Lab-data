# Kepler-1431

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26657021 | 3 | 2 min | 50,609 | 2460507 to 2460584 |
| Kepler | kplr011714231 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1431 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 229 | folded (SNR 13.2) | — | 0.01240 +0.00052 −0.00054 | 87.38 +1.02 −0.78 | 0.463 +0.107 −0.163 | 10.14 +0.66 −0.59 | 3.971 +0.155 −0.120 | 154 +13 −13 | ok, 227 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 246 transits folded at one period: T0 2455696.74205 ± 0.00319, P 5.8660960 ± 0.0000444 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1431 b folded, Kepler](figures/Kepler-1431_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1431 b subtracted; 50,356 points over 77.7827 d, white noise 31040 ppm; periods 0.5 to 38.891 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8503504 d | 7636 | 0.265 | 5.613 | 85 | candidate |
| 1.80725 d | 8594 | 0.444 | 5.435 | 38 | candidate |
| 12.9039 d | 7976 | 3.15 | 5.409 | 6 | candidate |
| 0.72259 d | 5476 | 0.42 | 5.369 | 96 | alias |
| 5.375786 d | 11110 | 0.721 | 5.259 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1431 b subtracted; 64,554 points over 1459.45 d, white noise 404.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.013876 d | 87.17 | 0.693 | 5.877 | 0 |  (0 transits with data) |
| 1.788999 d | 130.1 | 0.254 | 5.673 | 0 |  (0 transits with data) |
| 2.414565 d | 124.3 | 0.371 | 5.549 | 0 |  (0 transits with data) |
| 3.644206 d | 101.2 | 0.808 | 5.479 | 0 |  (0 transits with data) |
| 0.5848831 d | 65.6 | 0.3 | 5.409 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

