# TOI-2015

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 368287008 | 3 | 2 min | 31,415 | 2458956 to 2460452 |

## TOI-2015 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 14.8) | — | 0.07566 +0.00382 −0.00383 | 87.39 +0.25 −0.23 | 0.792 +0.038 −0.039 | 17.38 +0.99 −0.85 | 1.070 +0.049 −0.046 | 5724 +593 −566 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2459702.87847 ± 0.00079, P 3.3491378 ± 0.00000612 d, 6640 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 12280 m/s, mass < 44.51 M Jup (95%), e held. The catalogue: K 14.4 m/s, 0.02894644 M Jup, e 0.0789.

![TOI-2015 b folded, TESS](figures/TOI-2015_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2015 b subtracted; 31,203 points over 1496.48 d, white noise 6129 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.01019 d | 7579 | 1.32 | 7.218 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 15.31968 d | 7579 | 1.32 | 7.218 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 26.07033 d | 7579 | 1.32 | 7.217 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 3.34647 d | 2679 | 1.04 | 6.742 | 16 | residue (one transit deviates (epoch 444, 4.1σ; another planet's transit or a gap's edge?)) |
| 3.925398 d | 2905 | 1.01 | 6.296 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

