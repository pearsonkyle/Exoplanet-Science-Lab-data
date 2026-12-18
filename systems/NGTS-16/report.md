# NGTS-16

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 166806344 | 3 | 2 min | 39,444 | 2461207 to 2461318 |

## NGTS-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | folded (SNR 21.7) | — | 0.10181 +0.00309 −0.00352 | 85.45 +0.34 −0.30 | 0.779 +0.029 −0.036 | 9.83 +0.38 −0.36 | 2.950 +0.101 −0.093 | 10365 +640 −704 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 16 transits folded at one period: T0 2461260.44689 ± 0.00173, P 4.8451460 ± 0.000262 d, 9430 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 4; HARPS15 EGGS · DRS 3.3.6, 6): the sets are too coarse for this planet: K < 5823 m/s, mass < 50.78 M Jup (95%), e held. The catalogue: K 74 m/s, 0.667 M Jup, e 0.

![NGTS-16 b folded, TESS](figures/NGTS-16_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-16 b subtracted; 38,833 points over 110.999 d, white noise 9933 ppm; periods 0.5 to 38.898 d; the periodogram's noise floor is SNR 2.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.838252 d | 2686 | 0.574 | 5.217 | 33 | candidate |
| 0.76309 d | 1858 | 0.436 | 4.796 | 77 | candidate |
| 4.093846 d | 1889 | 1.77 | 4.768 | 16 | unstable |
| 12.86299 d | 4360 | 1.52 | 4.767 | 4 | candidate |
| 5.13801 d | 2047 | 2.1 | 4.751 | 12 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

