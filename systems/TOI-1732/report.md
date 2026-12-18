# TOI-1732

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 470987100 | 3 | 2 min | 46,942 | 2458843 to 2459963 |

## TOI-1732 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 14.2) | — | 0.03358 +0.00110 −0.00111 | 89.29 +0.46 −0.55 | 0.182 +0.133 −0.118 | 14.60 +0.37 −0.36 | 2.183 +0.042 −0.047 | 1128 +75 −74 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459403.51435 ± 0.00189, P 4.1192493 ± 0.0000241 d, 1070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 853.6 m/s, mass < 4.979 M Jup (95%), e held.

![TOI-1732 b folded, TESS](figures/TOI-1732_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1732 b subtracted; 46,778 points over 1120.03 d, white noise 2155 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6816913 d | 510.4 | 0.299 | 6.004 | 97 | candidate |
| 30.37801 d | 1673 | 0.866 | 5.945 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.025495 d | 490.9 | 0.456 | 5.803 | 64 | alias |
| 1.010577 d | 614.9 | 0.284 | 5.77 | 65 | candidate |
| 1.058415 d | 576.8 | 0.346 | 5.737 | 60 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

