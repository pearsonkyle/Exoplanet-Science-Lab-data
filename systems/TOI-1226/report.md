# TOI-1226

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 177115354 | 41 | 30 min, 2 min | 567,005 | 2458325 to 2461046 |

## TOI-1226 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 231 | folded (SNR 21) | — | 0.02381 +0.00066 −0.00073 | 85.93 +0.32 −0.37 | 0.784 +0.027 −0.029 | 11.03 +0.55 −0.58 | 1.799 +0.036 −0.040 | 567 +32 −34 | ok, not converged, 232 windows |

TESS: too shallow to time transit by transit; all 299 transits folded at one period: T0 2459683.88760 ± 0.00156, P 3.9288044 ± 0.00000782 d, 485 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 603.8 m/s, mass < 4.922 M Jup (95%), e held.

![TOI-1226 b folded, TESS](figures/TOI-1226_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1226 b subtracted; 564,541 points over 2720.49 d, white noise 2253 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.8723 d | 514.4 | 2.33 | 7.161 | 19 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 42, 8.1σ; another planet's transit or a gap's edge?)) |
| 49.79286 d | 481.5 | 2.71 | 6.516 | 16 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 50, 6.9σ; another planet's transit or a gap's edge?)) |
| 29.92312 d | 316.6 | 3.01 | 6.33 | 30 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 5.2) |
| 74.49777 d | 443.4 | 3.1 | 5.807 | 12 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 33, 9.1σ; another planet's transit or a gap's edge?)) |
| 68.27762 d | 477.6 | 1.68 | 4.794 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

