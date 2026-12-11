# K2-15

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366696612 | 2 | 2 min | 31,765 | 2459553 to 2460286 |
| K2 | ktwo201736247 | 1 | 29 min | 3,392 | 2456810 to 2456890 |

## K2-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 9.35) | — | 0.03343 +0.00314 −0.00348 | 88.65 +0.39 −0.26 | 0.686 +0.096 −0.171 | 29.04 +2.15 −2.06 | 2.396 +0.306 −0.238 | 1118 +220 −221 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2456847.28455 ± 0.0024, P 11.8100400 ± 0.00123 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-15 b folded, K2](figures/K2-15_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-15 b subtracted; 31,649 points over 732.529 d, white noise 15030 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.03188 d | 10050 | 0.767 | 5.642 | 4 | unstable |
| 3.30766 d | 5581 | 0.814 | 5.637 | 12 | candidate |
| 0.9977858 d | 5717 | 0.206 | 5.592 | 45 | candidate |
| 2.826453 d | 6810 | 0.382 | 5.38 | 16 | candidate |
| 1.591275 d | 3527 | 0.75 | 5.276 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-15 b subtracted; 3,311 points over 79.9293 d, white noise 378.8 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.3204 d | 2157 | 0.689 | 8.603 | 0 |  (0 transits with data) |
| 22.04058 d | 3792 | 0.627 | 8.501 | 0 |  (0 transits with data) |
| 25.07024 d | 1006 | 5.62 | 8.282 | 2 | residue (single event: one transit carries 81% of the SNR²) |
| 11.00488 d | 1399 | 0.832 | 7.593 | 0 |  (0 transits with data) |
| 14.56015 d | 1057 | 1.39 | 7.214 | 4 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

