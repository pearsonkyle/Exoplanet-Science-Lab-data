# TOI-1685

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28900646 | 3 | 2 min | 43,910 | 2458816 to 2460663 |

## TOI-1685 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | folded (SNR 16.8) | — | 0.02869 +0.00104 −0.00109 | 85.61 +1.88 −1.45 | 0.405 +0.110 −0.158 | 5.29 +0.25 −0.26 | 0.917 +0.027 −0.025 | 823 +61 −62 | ok, 90 windows |

TESS: too shallow to time transit by transit; all 116 transits folded at one period: T0 2459739.63815 ± 0.000803, P 0.6691394 ± 0.00000101 d, 888 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (50 velocities: CARMENES VIS, 50; left out as too coarse for this planet: Gaia RVS): K 4.45 +1.32 −1.17 m/s, mass 0.0115 +0.0034 −0.0031 M Jup (3.7 M⊕), e 0.094 +0.086 −0.067 (consistent with zero: under 0.252 at 95%). The catalogue: K 3.76 m/s, 0.0096593 M Jup, e 0.

![TOI-1685 b folded, TESS](figures/TOI-1685_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1685 b subtracted; 43,681 points over 1846.7 d, white noise 2015 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.85841 d | 783.6 | 0.855 | 5.717 | 13 | candidate |
| 2.777011 d | 900.4 | 0.345 | 5.496 | 23 | candidate |
| 8.997448 d | 1128 | 0.721 | 5.453 | 7 | candidate |
| 3.084791 d | 537.3 | 1.14 | 5.287 | 18 | candidate |
| 0.5501579 d | 399.7 | 0.297 | 4.936 | 110 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

