# Kepler-1988

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268160366 | 9 | 30 min, 2 min, 10 min | 101,878 | 2458683 to 2460559 |
| Kepler | kplr007983117 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1988 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 16.2) | — | 0.00652 +0.00025 −0.00023 | 88.12 +1.30 −1.70 | 0.373 +0.239 −0.251 | 11.32 +0.79 −1.57 | 7.228 +0.172 −0.136 | 42 +3 −3 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455686.96783 ± 0.0066, P 11.4949845 ± 0.000179 d, 38.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1988 b folded, Kepler](figures/Kepler-1988_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1988 b subtracted; 101,418 points over 1875.84 d, white noise 2088 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Listed: 84.96718 d (7756 ppm, SNR 13.17, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.51469 d | 25020 | 0.472 | 20.9 | 0 |  (0 transits with data) |
| 93.73667 d | 22300 | 0.472 | 18.82 | 0 |  (0 transits with data) |
| 51.55536 d | 18850 | 0.472 | 18.66 | 1 |  (1 transit with data) |
| 70.87663 d | 15850 | 0.472 | 16.84 | 1 |  (1 transit with data) |
| 82.6931 d | 15100 | 0.472 | 16.01 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1988 b subtracted; 65,041 points over 1470.42 d, white noise 74.54 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.0894 d | 28.89 | 6.63 | 7.941 | 54 | threshold |
| 50.17512 d | 41.19 | 4.89 | 6.815 | 27 | alias |
| 12.54504 d | 16.13 | 7.88 | 6.814 | 107 | alias (odd/even depths differ by 4.1σ; odd/even depths differ by 3.4σ (26 and 10 ppm): an eclipsing binary at 25.0901 d?) |
| 26.0521 d | 21.46 | 6.71 | 5.786 | 53 | candidate |
| 5.407267 d | 17.06 | 2.16 | 5.613 | 245 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

