# TOI-1062

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299799658 | 10 | 2 min | 158,198 | 2458325 to 2460907 |

## TOI-1062 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | folded (SNR 22.3) | — | 0.02531 +0.00102 −0.00096 | 85.80 +0.17 −0.19 | 0.900 +0.011 −0.012 | 12.26 +0.40 −0.41 | 1.266 +0.040 −0.043 | 641 +53 −48 | ok, 59 windows |

TESS: too shallow to time transit by transit; all 69 transits folded at one period: T0 2459617.55150 ± 0.000985, P 4.1150494 ± 0.00000544 d, 468 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (85 velocities: HARPS post-2015, 85; left out as too coarse for this planet: Gaia RVS): K 6.33 +1.19 −1.33 m/s, mass 0.0361 +0.0062 −0.0067 M Jup (11.5 M⊕), e 0.661 +0.052 −0.080, ω 76.2 +16.7 −17.5°. The catalogue: K 4.27 m/s, 0.03193547 M Jup, e 0.177. Also fitted as velocity signals: TOI-1062 c (K 5.1 m/s). The sampler did not converge: the uncertainties are approximate.

![TOI-1062 b folded, TESS](figures/TOI-1062_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1062 b subtracted; 157,392 points over 2581.72 d, white noise 762.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.95565 d | 524.7 | 2.63 | 7.454 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 66.23664 d | 527.4 | 2.63 | 7.453 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 77.69131 d | 284.9 | 7.85 | 7.25 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 39.91001 d | 178.6 | 7.72 | 6.524 | 5 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 8.0; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (513 and 154 ppm): an eclipsing binary at 79.8200 d?) |
| 4.339092 d | 173.5 | 0.593 | 5.333 | 45 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

