# GJ 3929

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188589164 | 3 | 2 min | 39,128 | 2458956 to 2460452 |

## GJ 3929 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 16.8) | — | 0.03068 +0.00105 −0.00103 | 88.62 +0.65 −0.44 | 0.391 +0.105 −0.175 | 16.30 +0.79 −0.79 | 1.173 +0.026 −0.026 | 941 +65 −62 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 28 transits folded at one period: T0 2459704.64793 ± 0.00103, P 2.6162634 ± 0.00000626 d, 950 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: CARMENES VIS, 33; left out as too coarse for this planet: Gaia RVS): K 3.07 +0.90 −1.04 m/s, mass 0.0095 +0.0030 −0.0031 M Jup (3.0 M⊕), e 0.085 +0.091 −0.062 (consistent with zero: under 0.284 at 95%). The catalogue: K 1.77 m/s, 0.00550612 M Jup, e 0. Also fitted as velocity signals: GJ 3929 c (K 3.8 m/s).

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

