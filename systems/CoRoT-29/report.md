# CoRoT-29

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 370736259 | 1 | 2 min | 11,991 | 2460480 to 2460506 |

## CoRoT-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | folded (SNR 7.18) | — | 0.14397 +0.05008 −0.01816 | 85.59 +2.21 −2.09 | 0.627 +0.265 −0.317 | 8.09 +0.58 −0.60 | 2.588 +0.300 −0.356 | 20728 +16930 −4899 | ok, 6 windows |

TESS: too shallow to time transit by transit; all 9 transits folded at one period: T0 2460493.59683 ± 0.00293, P 2.8521007 ± 0.0011 d, 21400 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (19 velocities: HARPS03 · DRS 3.3.6, 19): the amplitude is not measured: K < 40120 m/s, mass < 210.8 M Jup (95%), e 0.349 +0.324 −0.240 (consistent with zero: under 0.819 at 95%). The catalogue: K 125 m/s, 0.85 M Jup, e 0.082.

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

