# K2-68

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38258419 | 1 | 2 min | 15,988 | 2460803 to 2460828 |
| K2 | ktwo206159027 | 1 | 29 min | 3,062 | 2456977 to 2457046 |

## K2-68 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 17.3) | — | 0.02731 +0.00095 −0.00082 | 89.40 +0.43 −0.64 | 0.212 +0.196 −0.147 | 20.20 +1.04 −1.33 | 3.031 +0.120 −0.113 | 746 +53 −44 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2457014.57161 ± 0.00193, P 8.0539594 ± 0.000783 d, 917 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-68 b folded, K2](figures/K2-68_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-68 b subtracted; 15,918 points over 24.9663 d, white noise 3562 ppm; periods 0.5 to 12.483 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.687643 d | 1605 | 0.894 | 5.414 | 7 | candidate |
| 4.141354 d | 1432 | 1.02 | 4.824 | 6 | alias |
| 1.630258 d | 1278 | 0.562 | 4.793 | 14 | candidate |
| 3.98216 d | 2038 | 0.555 | 4.65 | 5 | candidate |
| 1.866244 d | 1363 | 0.538 | 4.536 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-68 b subtracted; 2,992 points over 68.9366 d, white noise 144 ppm; periods 0.5 to 34.468 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.26872 d | 1932 | 2.76 | 14.14 | 1 |  (1 transit with data; odd/even depths differ by 8.8σ (32 and 1902 ppm): an eclipsing binary at 56.5374 d?) |
| 7.942452 d | 654.6 | 3 | 13.09 | 8 | residue (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 25.8) |
| 17.64238 d | 2336 | 0.818 | 12.38 | 0 |  (0 transits with data) |
| 15.92615 d | 2377 | 0.789 | 12.37 | 0 |  (0 transits with data) |
| 19.34072 d | 2391 | 0.776 | 12.37 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

