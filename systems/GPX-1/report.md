# GPX-1

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 245392284 | 3 | 30 min, 2 min | 32,805 | 2458791 to 2460636 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 14.08 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.025 mmag (an upper bound).

## GPX-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 20.3) | — | 0.08573 +0.00306 −0.00282 | 79.20 +0.66 −0.69 | 0.826 +0.022 −0.025 | 4.40 +0.16 −0.18 | 2.186 +0.076 −0.067 | 7350 +534 −475 | ok, 38 windows |

TESS: too shallow to time transit by transit; all 47 transits folded at one period: T0 2459714.05547 ± 0.00137, P 1.7445636 ± 0.00000449 d, 6920 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the amplitude is not measured: K < 7014 m/s, mass < 48.82 M Jup (95%), e 0.459 +0.231 −0.279 (consistent with zero: under 0.745 at 95%). The catalogue: K 2310 m/s, 19.7 M Jup, e 0.

![GPX-1 b folded, TESS](figures/GPX-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GPX-1 b subtracted; 32,610 points over 1845.33 d, white noise 8992 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.95608 d | 7130 | 5.5 | 6.732 | 5 | candidate (single event: one transit carries 51% of the SNR²) |
| 41.59969 d | 11110 | 3.92 | 5.818 | 2 | untested (single event: one transit carries 71% of the SNR²) |
| 2.229672 d | 1345 | 4.91 | 5.795 | 31 | unstable |
| 0.7455927 d | 838.4 | 3.77 | 5.618 | 90 | alias |
| 0.9216045 d | 1066 | 1.97 | 5.458 | 75 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

