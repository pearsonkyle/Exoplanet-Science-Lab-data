# HD 106315

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56815340 | 2 | 2 min | 26,907 | 2459553 to 2460799 |

## HD 106315 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 2 | 13.2 | 0.02124 +0.00123 −0.00130 | 87.17 +0.23 −0.22 | 0.803 +0.029 −0.030 | 15.08 +0.78 −0.63 | 3.307 +0.133 −0.140 | 451 +54 −54 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![HD 106315 b folded, TESS](figures/HD_106315_b_tess_fold.svg)

## HD 106315 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 29.6 | — | — | — | — | — | — | not constrained (the likelihood is flat), 2 windows |

TESS fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

![HD 106315 c folded, TESS](figures/HD_106315_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 106315 b, HD 106315 c subtracted; 26,752 points over 1245.61 d, white noise 535.9 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.46. Listed: 21.99575 d (367.3 ppm, SNR 8.692, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.55319 d | 437.1 | 7.15 | 8.967 | 3 | alias (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.4σ (666 and 298 ppm): an eclipsing binary at 39.1064 d?) |
| 21.99575 d | 367.3 | 4.72 | 8.692 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 19.83133 d | 552.7 | 2.2 | 8.066 | 2 | candidate (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (330 and 793 ppm): an eclipsing binary at 39.6627 d?) |
| 24.63745 d | 613.3 | 4.27 | 8.001 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 19.24801 d | 613.3 | 4.27 | 8.001 | 2 | alias (single event: one transit carries 92% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

