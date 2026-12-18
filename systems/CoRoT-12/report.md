# CoRoT-12

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 280210963 | 3 | 2 min | 46,237 | 2458468 to 2460689 |

## CoRoT-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | folded (SNR 19.7) | — | 0.16107 +0.00558 −0.00553 | 86.98 +1.30 −0.95 | 0.444 +0.105 −0.180 | 8.39 +0.53 −0.48 | 2.775 +0.092 −0.085 | 25943 +1828 −1752 | ok, 23 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459579.62022 ± 0.00206, P 2.8280591 ± 0.00000909 d, 24700 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: HARPS03 EGGS · DRS 3.3.6, 4; HARPS03 · DRS 3.3.6, 10): the amplitude is not measured: K < 361.7 m/s, mass < 2.034 M Jup (95%), e 0.530 +0.171 −0.418 (consistent with zero: under 0.796 at 95%). The catalogue: K 125.5 m/s, 0.917 M Jup, e 0.07.

![CoRoT-12 b folded, TESS](figures/CoRoT-12_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-12 b subtracted; 46,057 points over 2220.61 d, white noise 42830 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.350207 d | 13600 | 2 | 6.156 | 8 | candidate |
| 1.737723 d | 9327 | 0.864 | 5.895 | 36 | candidate |
| 0.5104115 d | 6709 | 0.477 | 5.873 | 125 | candidate |
| 0.8092937 d | 8202 | 0.424 | 5.444 | 80 | candidate |
| 1.020824 d | 8060 | 0.549 | 5.372 | 63 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

