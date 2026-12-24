# EPIC 201841433

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380583651 | 3 | 2 min | 47,958 | 2459527 to 2460286 |
| K2 | ktwo201841433 | 1 | 29 min | 3,420 | 2456810 to 2456890 |

## EPIC 201841433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| K2 | 18 | not recovered (fold SNR 6.23) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.23; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201841433 b subtracted; 47,801 points over 759.03 d, white noise 15830 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.864708 d | 8145 | 0.566 | 6.29 | 12 | candidate |
| 2.512545 d | 5025 | 0.514 | 5.601 | 27 | candidate |
| 1.296453 d | 4636 | 0.31 | 5.437 | 49 | candidate |
| 2.191166 d | 3711 | 0.746 | 5.328 | 31 | candidate |
| 0.5332733 d | 3289 | 0.231 | 5.314 | 124 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201841433 b subtracted; 3,349 points over 79.9293 d, white noise 351.6 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.35. Listed: 37.59127 d (860.4 ppm, SNR 9.263, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.59127 d | 860.4 | 5.49 | 9.263 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 3.711804 d | 770 | 0.813 | 9.032 | 0 |  (0 transits with data) |
| 3.930184 d | 856.4 | 0.596 | 7.994 | 0 |  (0 transits with data) |
| 2.475444 d | 503.3 | 0.831 | 7.41 | 0 |  (0 transits with data) |
| 2.785693 d | 421.8 | 1.23 | 7.366 | 11 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 19.9; odd/even depths differ by 7.0σ; odd/even depths differ by 6.4σ (64 and 803 ppm): an eclipsing binary at 5.5714 d?) |

![Periodogram, K2](figures/residual_k2.svg)
