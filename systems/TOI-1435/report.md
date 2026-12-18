# TOI-1435

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 153976959 | 8 | 2 min, 30 min | 110,104 | 2458683 to 2460395 |

## TOI-1435 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 252 | folded (SNR 11.6) | — | 0.01155 +0.00055 −0.00053 | 86.85 +2.12 −2.65 | 0.209 +0.162 −0.140 | 3.77 +0.14 −0.16 | 1.383 +0.045 −0.049 | 133 +13 −12 | ok, 253 windows |

TESS: too shallow to time transit by transit; all 306 transits folded at one period: T0 2459539.33399 ± 0.00126, P 0.6858240 ± 0.00000175 d, 137 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 385 m/s, mass < 1.578 M Jup (95%), e held.

![TOI-1435 b folded, TESS](figures/TOI-1435_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1435 b subtracted; 109,654 points over 1711.39 d, white noise 1008 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.07582 d | 884.3 | 1.09 | 7.201 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 98.23017 d | 706.4 | 2.12 | 6.35 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 6.415975 d | 226.2 | 0.97 | 5.349 | 25 | candidate |
| 2.556694 d | 152.6 | 0.842 | 5.201 | 60 | candidate |
| 13.27329 d | 348.9 | 1.01 | 5.172 | 10 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 124, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

