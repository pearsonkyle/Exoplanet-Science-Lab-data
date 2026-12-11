# HD 2685

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267263253 | 7 | 2 min | 111,543 | 2458325 to 2460907 |

## HD 2685 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 40 | 0.437 | 0.09468 +0.00000 −0.00045 | 88.35 +0.50 −0.00 | 0.218 +0.000 −0.064 | 7.57 +0.06 −0.01 | 4.496 +0.012 −0.000 | 8964 +0 −84 | ok, not converged, 40 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 40 times over 7.1 yr; T0 2459753.692716 ± 0.000056, P 4.12690467 ± 2.3e-7 d; χ²ᵣ 1.27, scatter 0.8574 min (median error 0.437 min). No flag.

No period stands out in the O − C.

Period change (not significant): -20.94 ± 22.3 ms/yr (ΔBIC 2.569).

![O − C of HD 2685 b](figures/HD_2685_b_oc.svg)

![HD 2685 b folded, TESS](figures/HD_2685_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 2685 b subtracted; 110,979 points over 2581.72 d, white noise 709.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.62. Listed: 84.87144 d (2686 ppm, SNR 25.61, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.95804 d | 2752 | 6.05 | 25.75 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 84.87144 d | 2686 | 5.55 | 25.61 | 2 | threshold (single event: one transit carries 88% of the SNR²) |
| 76.12411 d | 2624 | 8.52 | 25.22 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 9, -3.4σ; another planet's transit or a gap's edge?)) |
| 96.88414 d | 2641 | 7.82 | 25.15 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 7.1σ (1227 and 2763 ppm): an eclipsing binary at 193.7683 d?) |
| 98.07353 d | 2789 | 10.9 | 24.94 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 14.9σ (655 and 2924 ppm): an eclipsing binary at 196.1471 d?; odd/even transits offset by -297.5 min (6.7σ): an eccentric eclipsing binary at 196.1471 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

