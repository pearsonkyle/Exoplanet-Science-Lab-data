# TOI-1799

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 8967242 | 2 | 2 min | 31,441 | 2458900 to 2459636 |

## TOI-1799 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 8.32) | — | 0.01349 +0.00077 −0.00076 | 88.87 +0.69 −0.62 | 0.320 +0.160 −0.195 | 16.15 +0.75 −0.80 | 3.192 +0.161 −0.142 | 182 +21 −20 | ok, 8 windows |

TESS: too shallow to time transit by transit; all 8 transits folded at one period: T0 2459266.20277 ± 0.00395, P 7.0857219 ± 0.000132 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 264.4 m/s, mass < 2.462 M Jup (95%), e held. The catalogue: K 1.4 m/s, 0.01258541 M Jup, e 0.

![TOI-1799 b folded, TESS](figures/TOI-1799_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1799 b, TOI-1799.01 subtracted; 31,328 points over 735.801 d, white noise 446.2 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.45881 d | 170.4 | 1.02 | 5.549 | 9 | candidate |
| 1.359579 d | 91.09 | 0.952 | 5.507 | 33 | candidate |
| 4.450511 d | 183 | 0.775 | 5.195 | 9 | candidate |
| 6.693316 d | 195.9 | 1.18 | 5.103 | 5 | unstable |
| 4.671756 d | 187.7 | 0.786 | 5.053 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

