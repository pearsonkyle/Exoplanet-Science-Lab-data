# HAT-P-24

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 440777904 | 8 | 2 min | 123,596 | 2458492 to 2460689 |

## HAT-P-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | 53 | 1.12 | 0.10022 +0.00000 −0.00079 | 87.79 +0.10 −0.00 | 0.293 +0.000 −0.011 | 7.48 +0.06 −0.00 | 3.716 +0.000 −0.020 | 10043 +0 −159 | ok, not converged, 53 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 53 times over 6.0 yr; T0 2459672.741789 ± 0.000129, P 3.35524509 ± 6.8e-7 d; χ²ᵣ 1.407, scatter 1.667 min (median error 1.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 48.34 ± 60.1 ms/yr (ΔBIC 3.059).

![O − C of HAT-P-24 b](figures/HAT-P-24_b_oc.svg)

![HAT-P-24 b folded, TESS](figures/HAT-P-24_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-24 b subtracted; 123,161 points over 2197.02 d, white noise 2062 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.45. Listed: 91.61803 d (4231 ppm, SNR 20.6, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.1873 d | 6413 | 2.91 | 25.22 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 12.6σ (1290 and 6457 ppm): an eclipsing binary at 92.3746 d?) |
| 85.97503 d | 3658 | 3.17 | 20.76 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, -10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ; odd/even depths differ by 14.8σ (960 and 6195 ppm): an eclipsing binary at 171.9501 d?) |
| 91.61803 d | 4231 | 2.47 | 20.6 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, -10.3σ; another planet's transit or a gap's edge?)) |
| 73.29442 d | 4231 | 2.47 | 20.6 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 14, -10.3σ; another planet's transit or a gap's edge?)) |
| 83.03398 d | 3811 | 2.91 | 20.56 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 12, -10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.8σ; odd/even depths differ by 14.8σ (6457 and 962 ppm): an eclipsing binary at 166.0680 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

