# HIP 65 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 201248411 | 11 | 2 min | 168,758 | 2458325 to 2461233 |

## HIP 65 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 240 | 238 | 0.659 | 0.33592 +0.16593 −0.14923 | 76.36 +2.06 −1.98 | 1.229 +0.181 −0.170 | 5.25 +0.07 −0.07 | 0.776 +0.007 −0.005 | 112842 +139009 −77990 | ok, not converged, 238 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 238 times over 8.0 yr; T0 2459934.898651 ± 0.000031, P 0.98097222 ± 2.6e-8 d; χ²ᵣ 0.7447, scatter 0.6033 min (median error 0.659 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1.908 ± 2.62 ms/yr (ΔBIC 4.941).

![O − C of HIP 65 A b](figures/HIP_65_A_b_oc.svg)

![HIP 65 A b folded, TESS](figures/HIP_65_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 65 A b subtracted; 167,939 points over 2907.48 d, white noise 973.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.32. Listed: 75.25571 d (2995 ppm, SNR 22.11, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.13849 d | 2790 | 7.19 | 25.24 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 46, -5.3σ; another planet's transit or a gap's edge?)) |
| 54.35096 d | 2997 | 3.96 | 22.12 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 52, -4.9σ; another planet's transit or a gap's edge?)) |
| 75.25571 d | 2995 | 3.96 | 22.11 | 2 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 37, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.5σ (2004 and 3789 ppm): an eclipsing binary at 150.5114 d?) |
| 97.22937 d | 3999 | 3.6 | 21.29 | 1 | alias (1 transit with data; odd/even depths differ by 9.1σ (4023 and 1198 ppm): an eclipsing binary at 194.4587 d?; odd/even transits offset by -117.4 min (12.2σ): an eccentric eclipsing binary at 194.4587 d?) |
| 67.88427 d | 3904 | 3.67 | 21.22 | 2 | alias (single event: one transit carries 100% of the SNR²; odd/even depths differ by 9.8σ (3980 and 957 ppm): an eclipsing binary at 135.7685 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
