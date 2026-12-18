# TOI-1184

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 233087860 | 41 | 2 min | 646,535 | 2458683 to 2460663 |

## TOI-1184 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 165 | folded (SNR 68.4) | — | 0.03136 +0.00049 −0.00042 | 87.82 +0.21 −0.23 | 0.683 +0.036 −0.038 | 17.98 +0.83 −0.83 | 1.888 +0.019 −0.017 | 984 +31 −26 | ok, not converged, 165 windows |

TESS: too shallow to time transit by transit; all 198 transits folded at one period: T0 2459673.08981 ± 0.00159, P 5.7484338 ± 0.000016 d, 889 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 317.8 m/s, mass < 2.299 M Jup (95%), e held. The catalogue: K 3 m/s, 0.02139519 M Jup, e 0.

![TOI-1184 b folded, TESS](figures/TOI-1184_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1184 b subtracted; 643,647 points over 1979.43 d, white noise 989.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.75378 d | 509.2 | 1.26 | 5.901 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 77.30212 d | 180.5 | 4.71 | 5.847 | 11 | candidate (inconsistent depths: χ²/dof 6.1) |
| 88.50952 d | 167.5 | 4.17 | 5.48 | 11 | candidate |
| 93.00134 d | 176.4 | 4.61 | 5.167 | 8 | candidate |
| 97.44355 d | 322.7 | 1.91 | 5.156 | 6 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

