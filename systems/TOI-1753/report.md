# TOI-1753

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 289580577 | 39 | 2 min | 587,563 | 2458683 to 2460663 |

## TOI-1753 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 152 | folded (SNR 29.8) | — | 0.02407 +0.00060 −0.00066 | 88.82 +0.68 −0.56 | 0.279 +0.117 −0.157 | 13.41 +0.36 −0.45 | 3.022 +0.057 −0.076 | 579 +29 −31 | ok, 76 windows |

TESS: too shallow to time transit by transit; all 202 transits folded at one period: T0 2459675.27225 ± 0.00276, P 5.3846070 ± 0.000026 d, 553 ppm in the fold.

TESS fit: 76 of 152 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 978.7 m/s, mass < 8.308 M Jup (95%), e held. The catalogue: K 6 m/s, 0.05222944 M Jup, e 0.

![TOI-1753 b folded, TESS](figures/TOI-1753_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1753 b subtracted; 584,946 points over 1979.43 d, white noise 1896 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.33391 d | 847.7 | 1.13 | 6.096 | 8 | candidate |
| 82.13679 d | 513.9 | 2.61 | 5.966 | 8 | candidate (inconsistent depths: χ²/dof 9.3) |
| 26.00987 d | 422.3 | 0.883 | 5.392 | 31 | alias |
| 73.35661 d | 349.8 | 3.35 | 5.155 | 11 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 24, 4.5σ; another planet's transit or a gap's edge?)) |
| 99.99331 d | 309.1 | 4.03 | 4.923 | 10 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 17, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

