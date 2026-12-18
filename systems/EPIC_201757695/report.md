# EPIC 201757695

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380546118 | 3 | 2 min | 47,761 | 2459527 to 2460286 |
| K2 | ktwo201757695 | 1 | 29 min | 3,383 | 2456810 to 2456890 |

## EPIC 201757695.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| K2 | 36 | not recovered (fold SNR 6.67) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.67; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201757695.02 subtracted; 47,602 points over 758.975 d, white noise 15400 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.62032 d | 10090 | 0.792 | 6.484 | 5 | candidate (single event: one transit carries 58% of the SNR²) |
| 21.01955 d | 8314 | 1.17 | 6.11 | 5 | candidate (single event: one transit carries 66% of the SNR²) |
| 20.60105 d | 10200 | 0.825 | 5.814 | 4 | candidate (single event: one transit carries 74% of the SNR²) |
| 4.244951 d | 7339 | 0.392 | 5.671 | 16 | candidate |
| 1.305819 d | 3069 | 0.667 | 5.629 | 51 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201757695.02 subtracted; 3,306 points over 79.9292 d, white noise 564 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.74749 d | 3102 | 1.75 | 10.05 | 3 | residue (single event: one transit carries 51% of the SNR²) |
| 33.15191 d | 3257 | 0.981 | 10.05 | 0 |  (0 transits with data) |
| 16.37705 d | 2441 | 1.44 | 9.474 | 3 | residue (odd/even depths differ by 4.4σ (745 and 3213 ppm): an eclipsing binary at 32.7541 d?) |
| 16.5756 d | 2801 | 0.696 | 9.103 | 0 |  (0 transits with data) |
| 17.51369 d | 2911 | 0.653 | 8.99 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

