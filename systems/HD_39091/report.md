# HD 39091

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 261136679 | 24 | 2 min | 393,701 | 2458325 to 2460907 |

## pi Men c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 93 | 91 | 1.69 | 0.01721 +0.00009 −0.00014 | 86.95 +0.22 −0.09 | 0.659 +0.010 −0.031 | 12.38 +0.35 −0.19 | 3.015 +0.002 −0.009 | 296 +3 −5 | ok, not converged, 91 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 91 times over 7.1 yr; T0 2459754.567900 ± 0.000128, P 6.26782218 ± 9.7e-7 d; χ²ᵣ 1.123, scatter 3.261 min (median error 1.69 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8.966 ± 85.4 ms/yr (ΔBIC 4.498).

![O − C of pi Men c](figures/pi_Men_c_oc.svg)

![pi Men c folded, TESS](figures/pi_Men_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** pi Men c subtracted; 391,758 points over 2581.72 d, white noise 136.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.86126 d | 772.5 | 1.74 | 40.26 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 84.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.0σ; odd/even depths differ by 37.8σ (84 and 1538 ppm): an eclipsing binary at 199.7225 d?) |
| 96.01835 d | 622.1 | 2.2 | 40.21 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 92.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.7σ; odd/even depths differ by 26.0σ (46 and 906 ppm): an eclipsing binary at 192.0367 d?) |
| 73.18782 d | 348.4 | 2.18 | 29.2 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 98.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.6σ; odd/even depths differ by 32.5σ (778 and 8 ppm): an eclipsing binary at 146.3756 d?) |
| 67.79235 d | 276.2 | 2.12 | 27.23 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 101.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.6σ; odd/even depths differ by 16.3σ (393 and 39 ppm): an eclipsing binary at 135.5847 d?) |
| 41.21385 d | 222.3 | 2.3 | 26.04 | 11 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 1035.7; odd/even depths differ by 14.1σ; odd/even depths differ by 13.4σ (12 and 287 ppm): an eclipsing binary at 82.4277 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

