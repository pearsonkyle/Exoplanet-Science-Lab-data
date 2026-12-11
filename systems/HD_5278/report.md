# HD 5278

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 263003176 | 9 | 2 min | 150,109 | 2458325 to 2460907 |

## HD 5278 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 17 | 4.13 | 0.01900 +0.00021 −0.00021 | 89.08 +0.17 −0.15 | 0.329 +0.048 −0.056 | 21.68 +0.40 −0.37 | 4.597 +0.032 −0.025 | 361 +8 −8 | ok, not converged, 17 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 17 times over 7.0 yr; T0 2459426.337029 ± 0.000611, P 14.33918847 ± 8.3e-6 d; χ²ᵣ 0.5443, scatter 2.941 min (median error 4.13 min). No flag.

No period stands out in the O − C.

Period change (not significant): 310.1 ± 1050 ms/yr (ΔBIC 2.745).

![O − C of HD 5278 b](figures/HD_5278_b_oc.svg)

![HD 5278 b folded, TESS](figures/HD_5278_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 5278 b subtracted; 149,332 points over 2581.72 d, white noise 315.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.9851 d | 541.5 | 1.62 | 11.33 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 31, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.0σ (1193 and 257 ppm): an eclipsing binary at 163.9702 d?) |
| 73.2994 d | 501.2 | 1.76 | 11.06 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 34, 7.9σ; another planet's transit or a gap's edge?)) |
| 91.62424 d | 501.1 | 1.76 | 11.06 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 27, 7.9σ; another planet's transit or a gap's edge?)) |
| 88.54423 d | 503.5 | 1.62 | 10.84 | 3 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 28, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 9.6σ (221 and 1193 ppm): an eclipsing binary at 177.0885 d?) |
| 86.26793 d | 227.1 | 4.8 | 9.367 | 2 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

