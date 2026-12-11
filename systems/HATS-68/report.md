# HATS-68

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 322307342 | 11 | 30 min, 2 min | 139,640 | 2458325 to 2461233 |

## HATS-68 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | 67 | 3.1 | 0.07586 +0.00040 −0.00044 | 82.91 +0.19 −0.17 | 0.763 +0.009 −0.010 | 6.18 +0.09 −0.08 | 3.397 +0.019 −0.020 | 5755 +61 −67 | ok, 67 windows |

**All missions on one line:** 67 times over 7.9 yr; T0 2460139.521686 ± 0.000285, P 3.58621945 ± 9.9e-7 d; χ²ᵣ 1.155, scatter 3.38 min (median error 3.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -69.04 ± 89.2 ms/yr (ΔBIC 3.512).

![O − C of HATS-68 b](figures/HATS-68_b_oc.svg)

![HATS-68 b folded, TESS](figures/HATS-68_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-68 b subtracted; 138,935 points over 2907.44 d, white noise 2559 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.80807 d | 2370 | 4.78 | 10.49 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 81.99284 d | 1453 | 4.79 | 8.344 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 22, 3.3σ; another planet's transit or a gap's edge?)) |
| 77.93973 d | 1501 | 4.73 | 8.285 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |
| 89.45069 d | 1301 | 4.43 | 8.262 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 21, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (2348 and 707 ppm): an eclipsing binary at 178.9014 d?) |
| 92.04466 d | 1139 | 6.71 | 7.959 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 20, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ (175 and 1281 ppm): an eclipsing binary at 184.0893 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

