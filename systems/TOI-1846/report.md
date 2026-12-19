# TOI-1846

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198385543 | 29 | 2 min | 429,331 | 2458765 to 2460663 |

## TOI-1846 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 150 | folded (SNR 31.9) | — | 0.03808 +0.00079 −0.00079 | 88.39 +0.28 −0.26 | 0.526 +0.060 −0.074 | 18.77 +0.83 −0.86 | 1.434 +0.023 −0.022 | 1450 +60 −59 | ok, not converged, 149 windows |

TESS: too shallow to time transit by transit; all 205 transits folded at one period: T0 2459715.32175 ± 0.00123, P 3.9306737 ± 0.00000884 d, 1440 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 798 m/s, mass < 3.43 M Jup (95%), e held.

![TOI-1846 b folded, TESS](figures/TOI-1846_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1846 b subtracted; 427,213 points over 1898.1 d, white noise 2965 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9440581 d | 261.4 | 0.663 | 8.421 | 639 | threshold |
| 99.94679 d | 1418 | 1.62 | 6.435 | 6 | candidate |
| 59.57708 d | 1641 | 0.942 | 6.115 | 6 | candidate (single event: one transit carries 52% of the SNR²) |
| 3.776309 d | 219.8 | 1.52 | 5.304 | 159 | unstable |
| 44.30279 d | 484.5 | 3.71 | 5.277 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

