# TOI-2031 A

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 470127886 | 15 | 30 min, 2 min | 154,383 | 2458791 to 2460663 |

## TOI-2031 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | 52 | 0.792 | 0.10528 +0.00041 −0.00043 | 88.21 +0.20 −0.17 | 0.356 +0.030 −0.036 | 11.38 +0.14 −0.13 | 4.023 +0.010 −0.011 | 11084 +86 −90 | ok, not converged, 52 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 52 times over 5.0 yr; T0 2459937.485723 ± 0.000106, P 5.71548669 ± 1.1e-6 d; χ²ᵣ 1.692, scatter 1.267 min (median error 0.792 min). No flag.

No period stands out in the O − C.

Period change (not significant): -91.78 ± 121 ms/yr (ΔBIC 2.976).

![O − C of TOI-2031 A b](figures/TOI-2031_A_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 563.5 m/s, mass < 5.349 M Jup (95%), e held. The catalogue: K 81 m/s, 0.8 M Jup, e 0.076.

![TOI-2031 A b folded, TESS](figures/TOI-2031_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2031 A b subtracted; 153,521 points over 1872.09 d, white noise 1439 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.70403 d | 1028 | 2.36 | 9.576 | 5 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 11.9) |
| 78.7699 d | 437.3 | 8.31 | 8.592 | 5 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 16.3) |
| 98.60607 d | 558.8 | 9 | 8.414 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (217 and 800 ppm): an eclipsing binary at 197.2121 d?) |
| 69.9331 d | 1112 | 2.56 | 8.371 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (301 and 1433 ppm): an eclipsing binary at 139.8662 d?) |
| 68.92063 d | 411.6 | 8.3 | 8.202 | 5 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 17.5) |

![Periodogram, TESS](figures/residual_tess.svg)

