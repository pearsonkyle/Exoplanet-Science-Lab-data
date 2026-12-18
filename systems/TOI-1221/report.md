# TOI-1221

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349095149 | 44 | 2 min | 712,852 | 2458325 to 2461046 |

## TOI-1221 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 11.7 | 0.02560 +0.00053 −0.00054 | 89.87 +0.08 −0.14 | 0.174 +0.172 −0.116 | 78.51 +1.87 −3.59 | 8.962 +0.177 −0.120 | 655 +27 −27 | ok, 11 windows |

**All missions on one line:** 11 times over 7.0 yr; T0 2459687.717972 ± 0.003460, P 91.68155203 ± 3.4e-4 d; χ²ᵣ 2.033, scatter 18.5 min (median error 11.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -40790 ± 34200 ms/yr (ΔBIC -0.4859).

![O − C of TOI-1221 b](figures/TOI-1221_b_oc.svg)

**Transits and velocities in one fit** (35 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 35; left out as too coarse for this planet: Gaia RVS): K 3.75 +1.10 −1.00 m/s, mass 0.0731 +0.0268 −0.0224 M Jup (23.2 M⊕), e 0.085 +0.087 −0.059 (consistent with zero: under 0.24 at 95%).

![TOI-1221 b folded, TESS](figures/TOI-1221_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1221 b subtracted; 709,725 points over 2720.54 d, white noise 1028 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.10018 d | 186 | 1.76 | 6.049 | 27 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 69, 8.5σ; another planet's transit or a gap's edge?)) |
| 53.34902 d | 197.4 | 2.58 | 5.843 | 16 | unstable (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 49, 8.4σ; another planet's transit or a gap's edge?)) |
| 45.22012 d | 171.6 | 2.23 | 5.691 | 23 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 58, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (76 and 271 ppm): an eclipsing binary at 90.4402 d?) |
| 68.67538 d | 281.4 | 1.27 | 5.658 | 15 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 38, 7.1σ; another planet's transit or a gap's edge?)) |
| 74.06339 d | 230.5 | 2.19 | 5.553 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 35, 8.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

