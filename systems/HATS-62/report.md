# HATS-62

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 336732544 | 2 | 30 min, 2 min | 16,751 | 2458325 to 2460828 |

## HATS-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 13 | 5.73 | 0.11795 +0.00265 −0.00293 | 87.99 +0.64 −0.48 | 0.337 +0.079 −0.104 | 9.63 +0.17 −0.17 | 2.780 +0.050 −0.054 | 13912 +633 −682 | ok, 13 windows |

**All missions on one line:** 13 times over 6.8 yr; T0 2460330.146702 ± 0.001070, P 3.27687862 ± 3.6e-6 d; χ²ᵣ 1.477, scatter 17.01 min (median error 5.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): -226.9 ± 12800 ms/yr (ΔBIC 2.564).

![O − C of HATS-62 b](figures/HATS-62_b_oc.svg)

![HATS-62 b folded, TESS](figures/HATS-62_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-62 b subtracted; 16,661 points over 2502.89 d, white noise 6463 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.13567 d | 13170 | 1.61 | 10.48 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ) |
| 38.52418 d | 13170 | 1.61 | 10.48 | 2 | untested (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?)) |
| 37.9315 d | 13170 | 1.61 | 10.48 | 2 | untested (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ) |
| 37.35678 d | 13170 | 1.61 | 10.48 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?)) |
| 36.79922 d | 13170 | 1.61 | 10.48 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ) |

![Periodogram, TESS](figures/residual_tess.svg)

