# CoRoT-29

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 370736259 | 1 | 2 min | 11,991 | 2460480 to 2460506 |

## CoRoT-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | folded (SNR 7.18) | — | 0.14175 +0.02307 −0.01576 | 86.96 +2.03 −2.65 | 0.486 +0.306 −0.312 | 9.00 +1.20 −1.11 | 2.420 +0.283 −0.282 | 20092 +7072 −4221 | ok, 6 windows |

TESS: too shallow to time transit by transit; all 9 transits folded at one period: T0 2460493.59683 ± 0.00293, P 2.8521007 ± 0.0011 d, 21400 ppm in the fold.

**Timing:** no transit could be timed one by one.

![CoRoT-29 b folded, TESS](figures/CoRoT-29_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-29 b subtracted; 11,900 points over 26.4056 d, white noise 43400 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8577032 d | 15880 | 0.467 | 5.141 | 21 | candidate |
| 1.055121 d | 24490 | 0.254 | 5.127 | 16 | candidate |
| 1.5051 d | 19680 | 0.582 | 4.95 | 10 | candidate |
| 5.553754 d | 20070 | 1.37 | 4.768 | 4 | candidate |
| 1.163459 d | 10670 | 1.27 | 4.758 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

