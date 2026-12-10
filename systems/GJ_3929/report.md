# GJ 3929

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188589164 | 3 | 2 min | 39,128 | 2458956 to 2460452 |

## GJ 3929 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 16.8) | — | 0.03049 +0.00106 −0.00104 | 89.19 +0.49 −0.52 | 0.243 +0.142 −0.144 | 17.05 +0.53 −0.64 | 1.167 +0.025 −0.026 | 930 +66 −63 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459704.64793 ± 0.00103, P 2.6162634 ± 0.00000626 d, 950 ppm in the fold.

**Timing:** no transit could be timed one by one.

![GJ 3929 b folded, TESS](figures/GJ_3929_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 3929 b subtracted; 38,926 points over 1496.49 d, white noise 1258 ppm; periods 0.5 to 35.594 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7818749 d | 523.7 | 0.155 | 6.282 | 71 | candidate |
| 6.671749 d | 851.8 | 0.403 | 6.125 | 10 | candidate |
| 2.399349 d | 662.5 | 0.264 | 5.858 | 23 | unstable |
| 1.1078 d | 475 | 0.251 | 5.808 | 48 | candidate |
| 1.84083 d | 406.9 | 0.448 | 5.409 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

