# TOI-1634

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 201186294 | 2 | 2 min | 24,881 | 2458791 to 2460663 |

## TOI-1634 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | folded (SNR 17.7) | — | 0.03680 +0.00111 −0.00120 | 85.94 +0.89 −0.76 | 0.480 +0.068 −0.093 | 6.77 +0.28 −0.28 | 1.032 +0.022 −0.022 | 1354 +83 −87 | ok, 36 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459726.44616 ± 0.000906, P 0.9893455 ± 0.00000166 d, 1370 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 817.6 m/s, mass < 2.529 M Jup (95%), e held. The catalogue: K 5 m/s, 0.01541712 M Jup, e 0.

![TOI-1634 b folded, TESS](figures/TOI-1634_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1634 b subtracted; 24,712 points over 1872.13 d, white noise 2000 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.303309 d | 908.4 | 1.18 | 5.905 | 7 | candidate |
| 8.866125 d | 906.8 | 1.54 | 5.826 | 5 | candidate |
| 2.215521 d | 562.8 | 1.14 | 5.79 | 19 | candidate |
| 4.201506 d | 582 | 1.8 | 5.746 | 10 | candidate (odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (264 and 910 ppm): an eclipsing binary at 8.4030 d?) |
| 2.845394 d | 715.6 | 1.12 | 5.729 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

