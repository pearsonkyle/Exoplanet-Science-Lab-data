# TOI-2094

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 356016119 | 40 | 2 min, 10 min | 603,264 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 40 sectors; 5-95 % range 3.423 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2094 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 17.1) | — | 0.04865 +0.00234 −0.00232 | 89.15 +0.06 −0.06 | 0.908 +0.014 −0.014 | 60.80 +3.57 −3.42 | 1.237 +0.042 −0.037 | 2367 +233 −221 | ok, 47 windows |

TESS: too shallow to time transit by transit; all 63 transits folded at one period: T0 2459668.56357 ± 0.000958, P 18.7931628 ± 0.0000315 d, 1830 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 2140 m/s, mass < 17.3 M Jup (95%), e held.

![TOI-2094 b folded, TESS](figures/TOI-2094_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2094 b subtracted; 600,617 points over 1979.43 d, white noise 3651 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.91191 d | 1065 | 2.12 | 6.252 | 10 | candidate |
| 38.18958 d | 795.9 | 1.56 | 6.122 | 22 | candidate (one transit deviates (epoch 49, 4.8σ; another planet's transit or a gap's edge?)) |
| 85.23208 d | 2142 | 0.5 | 5.376 | 7 | alias (single event: one transit carries 56% of the SNR²) |
| 59.27452 d | 1223 | 0.633 | 5.033 | 15 | candidate |
| 14.61251 d | 645.3 | 0.669 | 5.033 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

