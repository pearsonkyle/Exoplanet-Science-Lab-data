# TOI-1807

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 180695581 | 4 | 2 min | 51,497 | 2458900 to 2460395 |

## TOI-1807 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 132 | folded (SNR 14.8) | — | 0.01859 +0.00063 −0.00072 | 82.04 +1.39 −1.13 | 0.528 +0.056 −0.080 | 3.80 +0.13 −0.12 | 0.979 +0.029 −0.026 | 346 +24 −26 | ok, 132 windows |

TESS: too shallow to time transit by transit; all 184 transits folded at one period: T0 2459647.58953 ± 0.000869, P 0.5493721 ± 0.00000111 d, 318 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 109.3 m/s, mass < 0.3839 M Jup (95%), e held. The catalogue: K 2.18 m/s, 0.0076771 M Jup, e 0.

![TOI-1807 b folded, TESS](figures/TOI-1807_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1807 b subtracted; 51,262 points over 1494.59 d, white noise 777.4 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.78872 d | 877.4 | 6.98 | 7.447 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 32.25287 d | 877.4 | 6.98 | 7.447 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 31.82788 d | 799.5 | 5.88 | 7.205 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 36.7493 d | 891.3 | 5.4 | 7.063 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 33.37022 d | 1007 | 4.21 | 6.942 | 3 | alias (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

