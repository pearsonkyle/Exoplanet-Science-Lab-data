# TIC 393818343

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 393818343 | 2 | 2 min, 3 min | 21,498 | 2459797 to 2460533 |

## TIC 393818343 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 0.334 | 0.10296 +0.00055 −0.00049 | 89.62 +0.25 −0.35 | 0.107 +0.095 −0.071 | 25.94 +0.18 −0.33 | 4.113 +0.016 −0.016 | 10601 +114 −101 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): K 819.90 +201.10 −203.50 m/s, mass 9.4240 +2.0160 −2.2850 M Jup (2995.0 M⊕), e 0.464 +0.080 −0.106, ω 15.1 +15.0 −8.5°. The catalogue: K 412.5 m/s, 4.26 M Jup, e 0.6037.

![TIC 393818343 b folded, TESS](figures/TIC_393818343_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 393818343 b subtracted; 21,377 points over 736.033 d, white noise 599.7 ppm; periods 0.5 to 27.264 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.90584 d | 248.6 | 7.05 | 7.909 | 5 | unstable (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 54, -3.7σ; another planet's transit or a gap's edge?)) |
| 9.216305 d | 237.1 | 5.78 | 7.724 | 6 | unstable (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 8.4) |
| 10.55195 d | 196.1 | 7.14 | 7.317 | 5 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 10.3) |
| 8.369187 d | 207.9 | 5.6 | 6.97 | 5 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 10.3) |
| 11.11011 d | 224.6 | 5.18 | 6.892 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 66, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

