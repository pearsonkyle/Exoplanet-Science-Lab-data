# TOI-1442

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 235683377 | 43 | 2 min | 655,614 | 2458683 to 2460663 |

## TOI-1442 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2239 | folded (SNR 51.4) | — | 0.03329 +0.00088 −0.00091 | 85.33 +2.10 −1.61 | 0.397 +0.111 −0.168 | 4.88 +0.24 −0.26 | 0.618 +0.012 −0.014 | 1108 +60 −60 | ok, not converged, 559 windows |

TESS: too shallow to time transit by transit; all 2717 transits folded at one period: T0 2459672.98668 ± 0.000545, P 0.4090675 ± 3.9e-7 d, 1290 ppm in the fold.

TESS fit: 559 of 2234 windows fitted (one in 4), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1666 m/s, mass < 2.718 M Jup (95%), e held.

![TOI-1442 b folded, TESS](figures/TOI-1442_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1442 b subtracted; 652,737 points over 1979.43 d, white noise 4361 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.18257 d | 1112 | 3.93 | 8.21 | 11 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 10.5) |
| 46.21673 d | 680.6 | 5.09 | 7.414 | 19 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 22, 8.3σ; another planet's transit or a gap's edge?)) |
| 60.05169 d | 615.7 | 5.69 | 6.308 | 16 | candidate (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 6.9) |
| 65.2915 d | 707.5 | 3.82 | 6.192 | 17 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 7.9; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (345 and 1060 ppm): an eclipsing binary at 130.5830 d?) |
| 38.57773 d | 772.5 | 1.92 | 5.746 | 25 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 27, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (1318 and 314 ppm): an eclipsing binary at 77.1555 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

