# TOI-1710

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 445805961 | 9 | 2 min | 148,413 | 2458816 to 2460480 |

## TOI-1710 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 1.13 | 0.04984 +0.00035 −0.00030 | 89.74 +0.17 −0.17 | 0.181 +0.107 −0.115 | 38.01 +0.52 −0.98 | 5.278 +0.020 −0.020 | 2484 +35 −30 | ok, 8 windows |

**All missions on one line:** 8 times over 4.5 yr; T0 2459516.897358 ± 0.000468, P 24.28337314 ± 1.9e-5 d; χ²ᵣ 2.867, scatter 1.704 min (median error 1.13 min). No flag.

Period change (not significant): -1195 ± 3000 ms/yr (ΔBIC 1.623).

![O − C of TOI-1710 b](figures/TOI-1710_b_oc.svg)

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 110.6 m/s, mass < 1.589 M Jup (95%), e held. The catalogue: K 4.2 m/s, 0.06009532 M Jup, e 0.05.

![TOI-1710 b folded, TESS](figures/TOI-1710_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1710 b subtracted; 147,839 points over 1663.54 d, white noise 593.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.11369 d | 759.2 | 5.67 | 11.74 | 2 | candidate (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.5σ (962 and 506 ppm): an eclipsing binary at 190.2274 d?) |
| 70.30111 d | 694.3 | 1.9 | 10.38 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 23, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1001 and 437 ppm): an eclipsing binary at 140.6022 d?) |
| 98.2727 d | 643.8 | 2.24 | 10.04 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (337 and 952 ppm): an eclipsing binary at 196.5454 d?) |
| 52.19745 d | 653.1 | 2.26 | 9.774 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -3.6σ; another planet's transit or a gap's edge?)) |
| 85.10172 d | 509.2 | 2.66 | 9.741 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 19, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (909 and 278 ppm): an eclipsing binary at 170.2034 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

