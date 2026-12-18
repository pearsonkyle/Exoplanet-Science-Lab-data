# TIC 88692598

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 88692598 | 2 | 30 min, 10 min | 4,229 | 2458870 to 2459636 |

## TIC 88692598 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | folded (SNR 7.38) | — | 0.03193 +0.00245 −0.00229 | 88.56 +0.95 −0.97 | 0.309 +0.193 −0.206 | 12.06 +0.52 −0.54 | 1.638 +0.095 −0.122 | 1019 +162 −141 | ok, 17 windows |

TESS: too shallow to time transit by transit; all 21 transits folded at one period: T0 2459251.99647 ± 0.0024, P 2.6490793 ± 0.0000288 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (63 velocities: Gaia RVS, 63): the sets are too coarse for this planet: K < 1037 m/s, mass < 4.693 M Jup (95%), e held.

![TIC 88692598 b folded, TESS](figures/TIC_88692598_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 88692598 b subtracted; 4,202 points over 765.326 d, white noise 1219 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6944859 d | 785.2 | 0.839 | 7.511 | 30 | threshold |
| 3.126673 d | 1173 | 1.03 | 6.319 | 9 | candidate |
| 4.319494 d | 2312 | 0.375 | 6.054 | 5 | candidate |
| 1.044754 d | 509.7 | 1.76 | 6.051 | 44 | candidate |
| 2.111704 d | 625.4 | 2.02 | 5.771 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

