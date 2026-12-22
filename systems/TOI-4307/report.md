# TOI-4307

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 141186075 | 42 | 2 min | 701,079 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 0.2465 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4307 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 20.7) | — | 0.01065 +0.00026 −0.00029 | 88.99 +0.11 −0.11 | 0.726 +0.036 −0.044 | 41.22 +2.29 −2.13 | 4.253 +0.118 −0.088 | 113 +6 −6 | ok, 33 windows |

TESS: too shallow to time transit by transit; all 42 transits folded at one period: T0 2459690.32201 ± 0.00394, P 32.6970152 ± 0.000164 d, 92.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 62.88 m/s, mass < 1.128 M Jup (95%), e held.

![TOI-4307 b folded, TESS](figures/TOI-4307_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4307 b, TOI-4307.02 subtracted; 697,794 points over 2720.53 d, white noise 229.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.96494 d | 41.39 | 3.03 | 7.279 | 31 | unstable (inconsistent depths: χ²/dof 5.2) |
| 40.72941 d | 43.35 | 3.03 | 6.604 | 23 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 8.0) |
| 54.30623 d | 38.34 | 4.82 | 6.4 | 17 | alias (inconsistent depths: χ²/dof 13.6) |
| 95.89477 d | 38.34 | 5.37 | 6.316 | 13 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 1, 11.2σ; another planet's transit or a gap's edge?)) |
| 68.9241 d | 68.05 | 1.68 | 6.091 | 16 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 1, 11.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

