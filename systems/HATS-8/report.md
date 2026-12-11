# HATS-8

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 96847781 | 1 | 2 min | 15,647 | 2460803 to 2460828 |

## HATS-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | folded (SNR 8.61) | — | 0.08017 +0.00524 −0.00560 | 87.41 +1.57 −1.33 | 0.426 +0.172 −0.249 | 9.48 +0.79 −0.84 | 2.852 +0.161 −0.153 | 6427 +867 −867 | ok, 6 windows |

TESS: too shallow to time transit by transit; all 7 transits folded at one period: T0 2460815.08537 ± 0.00315, P 3.5841748 ± 0.00156 d, 6560 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-8 b folded, TESS](figures/HATS-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-8 b subtracted; 15,574 points over 25.0964 d, white noise 13380 ppm; periods 0.5 to 12.548 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.68751 d | 3830 | 3.32 | 4.861 | 4 | candidate |
| 1.456004 d | 3810 | 0.707 | 4.365 | 16 | candidate |
| 4.61712 d | 4393 | 1.91 | 4.337 | 4 | candidate |
| 1.966297 d | 4603 | 0.661 | 4.328 | 11 | candidate |
| 2.945812 d | 3405 | 1.81 | 4.263 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

