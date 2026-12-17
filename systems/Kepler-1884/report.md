# Kepler-1884

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272707494 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007463685 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1884 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 148 | folded (SNR 9.44) | — | 0.01056 +0.00058 −0.00053 | 89.22 +0.56 −0.83 | 0.209 +0.194 −0.150 | 15.20 +0.72 −1.04 | 4.429 +0.191 −0.189 | 111 +13 −11 | ok, 148 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 162 transits folded at one period: T0 2455690.90037 ± 0.00513, P 8.9883816 ± 0.000109 d, 103 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1884 b folded, Kepler](figures/Kepler-1884_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1884 b subtracted; 36,391 points over 52.654 d, white noise 52090 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.18701 d | 29510 | 1.64 | 5.496 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 6.817321 d | 30650 | 0.664 | 5.439 | 7 | candidate |
| 8.086798 d | 20560 | 1.65 | 5.034 | 6 | candidate |
| 1.386854 d | 10170 | 0.859 | 4.955 | 37 | candidate |
| 1.483815 d | 17010 | 0.304 | 4.936 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1884 b subtracted; 64,573 points over 1459.45 d, white noise 357.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.19887 d | 202.1 | 2.56 | 6.09 | 28 | candidate |
| 4.159429 d | 100.4 | 0.782 | 5.576 | 0 |  (0 transits with data) |
| 3.018576 d | 93.28 | 0.647 | 5.519 | 0 |  (0 transits with data) |
| 0.9458564 d | 61.64 | 0.443 | 5.42 | 0 |  (0 transits with data) |
| 4.526442 d | 80.94 | 1.17 | 5.335 | 109 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

