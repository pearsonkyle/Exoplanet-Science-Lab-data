# TOI-1775

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9348006 | 2 | 2 min | 32,633 | 2458870 to 2459636 |

## TOI-1775 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.03 | 0.09065 +0.00085 −0.00091 | 89.69 +0.22 −0.25 | 0.127 +0.098 −0.087 | 23.06 +0.27 −0.36 | 3.669 +0.026 −0.027 | 8217 +154 −165 | ok, 4 windows |

**All missions on one line:** 4 times over 2.1 yr; T0 2459256.464940 ± 0.000352, P 10.24054655 ± 9.7e-6 d; χ²ᵣ 0.07187, scatter 0.1939 min (median error 1.03 min). No flag.

![O − C of TOI-1775 b](figures/TOI-1775_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1048 m/s, mass < 10.77 M Jup (95%), e held. The catalogue: K 29.8 m/s, 0.30204978 M Jup, e 0.

![TOI-1775 b folded, TESS](figures/TOI-1775_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1775 b subtracted; 32,541 points over 765.512 d, white noise 1620 ppm; periods 0.5 to 34.427 d; the periodogram's noise floor is SNR 4.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.68437 d | 1562 | 3.25 | 9.729 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 50, -4.5σ; another planet's transit or a gap's edge?)) |
| 6.269015 d | 858.2 | 3.1 | 9.067 | 9 | candidate (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 10.5) |
| 20.24931 d | 1834 | 2.99 | 8.858 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (987 and 2692 ppm): an eclipsing binary at 40.4986 d?) |
| 7.336987 d | 922.1 | 4.01 | 8.481 | 5 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 12.9; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (318 and 1362 ppm): an eclipsing binary at 14.6740 d?) |
| 5.104332 d | 680.6 | 3.55 | 8.244 | 10 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 10.2; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (1074 and 298 ppm): an eclipsing binary at 10.2087 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

