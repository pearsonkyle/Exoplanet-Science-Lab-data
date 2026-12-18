# TOI-172

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29857954 | 5 | 30 min, 2 min | 61,200 | 2458325 to 2460907 |

## TOI-172 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 2.46 | 0.05925 +0.00060 −0.00060 | 87.05 +1.15 −0.80 | 0.356 +0.080 −0.129 | 10.69 +0.43 −0.39 | 4.751 +0.036 −0.033 | 3510 +72 −70 | ok, 11 windows |

**All missions on one line:** 11 times over 7.1 yr; T0 2459909.562541 ± 0.000477, P 9.47690334 ± 4.9e-6 d; χ²ᵣ 0.4962, scatter 1.574 min (median error 2.46 min). No flag.

No period stands out in the O − C.

Period change (not significant): -18.38 ± 465 ms/yr (ΔBIC 2.396).

![O − C of TOI-172 b](figures/TOI-172_b_oc.svg)

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 5797 m/s, mass < 63.05 M Jup (95%), e held. The catalogue: K 517.6 m/s, 5.42 M Jup, e 0.3806.

![TOI-172 b folded, TESS](figures/TOI-172_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-172 b subtracted; 60,889 points over 2581.74 d, white noise 1494 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.86. Listed: 67.87076 d (3807 ppm, SNR 20.16, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.87076 d | 3807 | 1.72 | 20.16 | 2 | candidate (single event: one transit carries 57% of the SNR²; odd/even depths differ by 3.5σ (4875 and 3424 ppm): an eclipsing binary at 135.7415 d?) |
| 63.18958 d | 2536 | 2.04 | 17.96 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 39, -7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (2203 and 3184 ppm): an eclipsing binary at 126.3792 d?) |
| 53.89737 d | 2595 | 1.72 | 16.93 | 3 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 46, -8.9σ; another planet's transit or a gap's edge?)) |
| 57.26554 d | 2355 | 2.03 | 16.68 | 3 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 43, -8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.0σ (471 and 3517 ppm): an eclipsing binary at 114.5311 d?) |
| 59.11283 d | 2349 | 1.87 | 16.62 | 3 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 43, -8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (1909 and 3298 ppm): an eclipsing binary at 118.2257 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

