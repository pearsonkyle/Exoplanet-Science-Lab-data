# TOI-1105

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274151135 | 9 | 30 min, 2 min | 117,787 | 2458628 to 2460881 |

## TOI-1105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 5.03 | 0.03869 +0.00074 −0.00076 | 88.52 +0.16 −0.16 | 0.676 +0.037 −0.042 | 26.12 +1.20 −1.25 | 2.509 +0.042 −0.033 | 1497 +58 −58 | ok, 18 windows |

**All missions on one line:** 18 times over 6.2 yr; T0 2459891.348142 ± 0.001530, P 10.86794893 ± 2.1e-5 d; χ²ᵣ 3.748, scatter 9.899 min (median error 5.03 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3072 ± 2060 ms/yr (ΔBIC -5.472).

![O − C of TOI-1105 b](figures/TOI-1105_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 477.9 m/s, mass < 4.433 M Jup (95%), e held.

![TOI-1105 b folded, TESS](figures/TOI-1105_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1105 b subtracted; 117,254 points over 2252.64 d, white noise 1182 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.7358 d | 1020 | 4.25 | 12.21 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 35, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (1266 and 678 ppm): an eclipsing binary at 123.4716 d?) |
| 58.16575 d | 1441 | 2.17 | 11.95 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 25, -6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (1198 and 2339 ppm): an eclipsing binary at 116.3315 d?) |
| 74.0829 d | 1251 | 4.25 | 11.76 | 2 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 29, 3.6σ; another planet's transit or a gap's edge?)) |
| 91.74674 d | 1340 | 2.35 | 11.75 | 3 | candidate (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 25.6) |
| 90.15592 d | 1268 | 2.79 | 11.68 | 3 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 16, -7.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

