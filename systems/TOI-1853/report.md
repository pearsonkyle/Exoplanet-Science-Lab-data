# TOI-1853

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 73540072 | 2 | 30 min, 2 min | 11,587 | 2458930 to 2459692 |

## TOI-1853 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 19.3) | — | 0.03901 +0.00146 −0.00143 | 85.50 +1.20 −0.97 | 0.458 +0.086 −0.110 | 5.85 +0.22 −0.20 | 1.522 +0.055 −0.049 | 1522 +116 −109 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 41 transits folded at one period: T0 2459311.43536 ± 0.00137, P 1.2436283 ± 0.00000777 d, 1550 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 953.6 m/s, mass < 4.499 M Jup (95%), e held. The catalogue: K 48.8 m/s, 0.23031296 M Jup, e 0.03.

![TOI-1853 b folded, TESS](figures/TOI-1853_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1853 b subtracted; 11,486 points over 761.29 d, white noise 1377 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 3.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.299341 d | 1216 | 0.887 | 5.615 | 2 | candidate |
| 1.830222 d | 1142 | 0.374 | 5.478 | 8 | candidate |
| 9.595978 d | 780 | 2.21 | 5.169 | 4 | candidate |
| 1.065122 d | 727.9 | 0.434 | 5.006 | 15 | unstable |
| 5.462573 d | 523.1 | 2.98 | 4.864 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

