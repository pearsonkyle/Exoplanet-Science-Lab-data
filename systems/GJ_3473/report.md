# GJ 3473

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 452866790 | 4 | 2 min | 65,337 | 2458492 to 2460717 |

## GJ 3473 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 76 | folded (SNR 21.8) | — | 0.03258 +0.00088 −0.00092 | 88.37 +0.98 −0.77 | 0.266 +0.115 −0.158 | 9.36 +0.28 −0.31 | 0.974 +0.020 −0.019 | 1062 +58 −59 | ok, 76 windows |

TESS: too shallow to time transit by transit; all 85 transits folded at one period: T0 2459603.95264 ± 0.000866, P 1.1980048 ± 0.00000161 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (92 velocities: CARMENES VIS, 63; HARPS post-2015, 29; left out as too coarse for this planet: Gaia RVS): K 2.23 +0.43 −0.50 m/s, mass 0.0058 +0.0011 −0.0014 M Jup (1.9 M⊕), e 0.104 +0.116 −0.075 (consistent with zero: under 0.299 at 95%). The catalogue: K 2.21 m/s, 0.00585219 M Jup, e 0. Also fitted as velocity signals: GJ 3473 c (K 3.3 m/s).

![GJ 3473 b folded, TESS](figures/GJ_3473_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 3473 b subtracted; 65,075 points over 2225.3 d, white noise 2049 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 6.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.664691 d | 728.4 | 0.216 | 5.621 | 51 | candidate |
| 7.85576 d | 985.4 | 0.462 | 5.388 | 12 | candidate |
| 0.5964341 d | 322.3 | 0.333 | 5.353 | 154 | alias |
| 0.5643106 d | 374.7 | 0.227 | 5.264 | 162 | candidate |
| 9.621416 d | 714.9 | 0.988 | 5.208 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

