# TOI-1244

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219850915 | 39 | 2 min | 610,739 | 2458683 to 2460663 |

## TOI-1244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 140 | folded (SNR 44.4) | — | 0.03150 +0.00059 −0.00060 | 88.25 +0.30 −0.25 | 0.576 +0.056 −0.072 | 18.87 +1.04 −0.89 | 2.219 +0.028 −0.028 | 992 +37 −38 | ok, not converged, 140 windows |

TESS: too shallow to time transit by transit; all 174 transits folded at one period: T0 2459670.59627 ± 0.00187, P 6.4003118 ± 0.0000209 d, 923 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 839.9 m/s, mass < 6.469 M Jup (95%), e held. The catalogue: K 2.7 m/s, 0.02076592 M Jup, e 0.

![TOI-1244 b folded, TESS](figures/TOI-1244_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1244 b subtracted; 608,034 points over 1979.43 d, white noise 1717 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.81015 d | 395.1 | 2.49 | 5.208 | 9 | candidate (single event: one transit carries 61% of the SNR²) |
| 30.98751 d | 390.9 | 0.835 | 5.177 | 27 | candidate |
| 60.33686 d | 302.7 | 2.24 | 5.144 | 17 | candidate (one transit deviates (epoch 27, 4.3σ; another planet's transit or a gap's edge?)) |
| 24.71131 d | 207 | 2.21 | 5.083 | 34 | candidate |
| 87.68347 d | 494.9 | 1.14 | 4.828 | 11 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 11, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

