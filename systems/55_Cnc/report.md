# 55 Cnc

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 332064670 | 5 | 2 min, 3 min | 65,865 | 2458870 to 2461063 |

## 55 Cnc e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 129 | 127 | 1.32 | 0.01802 +0.00012 −0.00009 | 86.45 +1.92 −1.75 | 0.208 +0.095 −0.111 | 3.53 +0.06 −0.08 | 1.537 +0.004 −0.004 | 325 +4 −3 | ok, not converged, 127 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 127 times over 6.0 yr; T0 2459599.873414 ± 0.000090, P 0.73654645 ± 1.4e-7 d; χ²ᵣ 1.341, scatter 1.773 min (median error 1.32 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4.479 ± 11.9 ms/yr (ΔBIC 4.654).

![O − C of 55 Cnc e](figures/55_Cnc_e_oc.svg)

**Velocities:** no posterior.

![55 Cnc e folded, TESS](figures/55_Cnc_e_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** 55 Cnc e subtracted; 65,573 points over 2192.5 d, white noise 133.3 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 7.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.35311 d | 122 | 5.3 | 8.6 | 2 | untested (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 36, 2.9σ; another planet's transit or a gap's edge?)) |
| 58.52643 d | 206.8 | 1.77 | 8.114 | 2 | untested (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 37, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (330 and 113 ppm): an eclipsing binary at 117.0529 d?) |
| 54.13694 d | 206.8 | 1.77 | 8.114 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 40, 3.2σ; another planet's transit or a gap's edge?)) |
| 49.2154 d | 206.8 | 1.77 | 8.114 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 44, 3.2σ; another planet's transit or a gap's edge?)) |
| 46.07399 d | 206.8 | 1.77 | 8.114 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 47, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (330 and 113 ppm): an eclipsing binary at 92.1480 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

