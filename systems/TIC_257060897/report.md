# TIC 257060897

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257060897 | 20 | 30 min, 2 min | 204,474 | 2458683 to 2460584 |

## TIC 257060897 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 117 | 115 | 2.05 | 0.08516 +0.00053 −0.00055 | 84.57 +0.24 −0.43 | 0.560 +0.028 −0.019 | 5.75 +0.08 −0.16 | 4.701 +0.031 −0.024 | 7252 +90 −93 | ok, not converged, 58 windows |

TESS fit: 58 of 115 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 115 times over 5.2 yr; T0 2459715.508100 ± 0.000134, P 3.66003712 ± 8.7e-7 d; χ²ᵣ 0.9205, scatter 2.361 min (median error 2.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): 121.7 ± 93.8 ms/yr (ΔBIC 3.064).

![O − C of TIC 257060897 b](figures/TIC_257060897_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 1268 m/s, mass < 10.51 M Jup (95%), e held. The catalogue: K 74.1 m/s, 0.634 M Jup, e 0.039.

![TIC 257060897 b folded, TESS](figures/TIC_257060897_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 257060897 b subtracted; 203,477 points over 1900.95 d, white noise 1896 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.39723 d | 431.4 | 3.12 | 6.163 | 14 | candidate |
| 60.13357 d | 623.3 | 2.66 | 6.113 | 7 | candidate |
| 90.2967 d | 247.4 | 14.3 | 5.899 | 9 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 18, 7.8σ; another planet's transit or a gap's edge?)) |
| 51.16804 d | 272.9 | 14 | 5.467 | 8 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 33, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (439 and 100 ppm): an eclipsing binary at 102.3361 d?) |
| 52.03338 d | 237 | 11.9 | 5.381 | 11 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 32, 6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

