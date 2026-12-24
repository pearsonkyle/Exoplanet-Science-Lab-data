# TOI-2046

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 468574941 | 9 | 30 min, 2 min | 100,556 | 2458791 to 2460663 |

## TOI-2046 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 137 | 137 | 0.698 | — | — | — | — | — | — | no posterior, 137 windows |

TESS fit: The sampler stopped (time limit reached) with 2.8 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 137 times over 5.1 yr; T0 2460129.383678 ± 0.000045, P 1.49718697 ± 1.2e-7 d; χ²ᵣ 1.01, scatter 0.8854 min (median error 0.698 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8.82 ± 13 ms/yr (ΔBIC 4.452).

![O − C of TOI-2046 b](figures/TOI-2046_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2046 b subtracted; 100,051 points over 1872.09 d, white noise 1813 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.17859 d | 1749 | 11.9 | 11.66 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, -3.8σ; another planet's transit or a gap's edge?)) |
| 99.82182 d | 2218 | 5.94 | 11.29 | 2 | candidate (single event: one transit carries 99% of the SNR²; odd/even depths differ by 4.7σ (780 and 2215 ppm): an eclipsing binary at 199.6436 d?) |
| 66.63485 d | 1374 | 8.53 | 11.14 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.5σ (785 and 2185 ppm): an eclipsing binary at 133.2697 d?) |
| 72.42918 d | 1423 | 7.86 | 11.13 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (803 and 2179 ppm): an eclipsing binary at 144.8584 d?) |
| 90.02791 d | 1596 | 6.62 | 10.81 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 2, -3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
