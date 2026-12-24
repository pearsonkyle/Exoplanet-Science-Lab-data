# Kepler-1385

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123495717 | 12 | 30 min, 10 min, 2 min | 102,903 | 2458683 to 2460559 |
| Kepler | kplr009693006 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1385 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 101 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 469 | folded (SNR 15.1) | — | 0.00580 +0.00029 −0.00026 | 86.87 +2.22 −2.45 | 0.377 +0.212 −0.263 | 6.80 +0.58 −0.77 | 3.011 +0.164 −0.167 | 34 +3 −3 | ok, 458 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 502 transits folded at one period: T0 2455687.53398 ± 0.00252, P 2.8888036 ± 0.0000172 d, 34.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1385 b folded, Kepler](figures/Kepler-1385_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1385 b subtracted; 102,361 points over 1875.84 d, white noise 2619 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.56144 d | 17930 | 0.384 | 14.92 | 1 |  (1 transit with data) |
| 87.58529 d | 18310 | 0.384 | 14.55 | 1 |  (1 transit with data) |
| 95.69839 d | 12570 | 0.384 | 12.62 | 1 |  (1 transit with data; odd/even depths differ by 8.2σ (20798 and 4589 ppm): an eclipsing binary at 191.3968 d?) |
| 92.4736 d | 9587 | 0.615 | 11.52 | 1 |  (1 transit with data) |
| 74.90005 d | 1977 | 4.44 | 7.031 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1385 b subtracted; 65,037 points over 1470.42 d, white noise 104.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.94938 d | 23.51 | 1.38 | 5.51 | 212 | candidate |
| 1.234263 d | 15.52 | 0.743 | 5.343 | 0 |  (0 transits with data) |
| 1.026816 d | 17.23 | 0.485 | 5.322 | 0 |  (0 transits with data) |
| 1.524534 d | 12.29 | 1.29 | 4.994 | 537 | candidate |
| 1.686074 d | 13.73 | 1.05 | 4.815 | 110 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
