# K2-161

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349445839 | 2 | 2 min | 25,759 | 2459554 to 2460799 |
| K2 | ktwo201231064 | 1 | 29 min | 2,434 | 2457583 to 2457652 |

## K2-161 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 4 | 22.6 | 0.02680 +0.00190 −0.00165 | 83.32 +1.14 −1.02 | 0.843 +0.039 −0.057 | 7.24 +0.89 −0.71 | 5.783 +0.306 −0.309 | 718 +105 −86 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2457615.701354 ± 0.014800, P 9.28430476 ± 7.4e-3 d; χ²ᵣ 5.642, scatter 28.92 min (median error 22.6 min). No flag.

![O − C of K2-161 b](figures/K2-161_b_oc.svg)

![K2-161 b folded, K2](figures/K2-161_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-161 b subtracted; 25,625 points over 1244.89 d, white noise 2890 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.760774 d | 1583 | 1.76 | 7.36 | 6 | unstable |
| 23.73108 d | 1467 | 4.13 | 6.989 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 8.289506 d | 1016 | 4.76 | 6.865 | 5 | unstable (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 148, 4.0σ; another planet's transit or a gap's edge?)) |
| 3.036485 d | 453.7 | 6.87 | 6.029 | 12 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 406, 5.3σ; another planet's transit or a gap's edge?)) |
| 4.873203 d | 809.1 | 3.41 | 5.979 | 8 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 253, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-161 b subtracted; 2,367 points over 69.0389 d, white noise 194.2 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.24912 d | 463.2 | 8.79 | 7.268 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 14.1634 d | 373.8 | 8.92 | 6.941 | 4 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 4, 4.2σ; another planet's transit or a gap's edge?)) |
| 18.85061 d | 335.1 | 9.81 | 6.639 | 4 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 3, 4.3σ; another planet's transit or a gap's edge?)) |
| 9.423755 d | 261.2 | 9.91 | 6.018 | 6 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 6, 4.8σ; another planet's transit or a gap's edge?)) |
| 6.091962 d | 184.9 | 11.1 | 5.452 | 8 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 10, 6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

