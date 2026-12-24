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

**K2:** K2-68 b subtracted; 2,993 points over 68.9366 d, white noise 144.8 ppm; periods 0.5 to 34.468 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.9292 d | 1398 | 0.778 | 11.84 | 0 |  (0 transits with data) |
| 7.946267 d | 529.6 | 3.48 | 11.24 | 8 | residue (inconsistent depths: χ²/dof 15.6) |
| 25.29989 d | 1548 | 2.18 | 10.73 | 1 |  (1 transit with data) |
| 3.974639 d | 364 | 3.01 | 10.66 | 16 | residue (inconsistent depths: χ²/dof 16.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (556 and 196 ppm): an eclipsing binary at 7.9493 d?) |
| 1.989107 d | 229.9 | 2.64 | 9.332 | 32 | residue (inconsistent depths: χ²/dof 10.1; odd/even depths differ by 5.6σ; odd/even depths differ by 5.2σ (113 and 368 ppm): an eclipsing binary at 3.9782 d?) |

![Periodogram, K2](figures/residual_k2.svg)
