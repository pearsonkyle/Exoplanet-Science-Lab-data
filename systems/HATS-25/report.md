# HATS-25

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437333618 | 3 | 2 min | 46,546 | 2458600 to 2460066 |

## HATS-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 1.91 | 0.11915 +0.00126 −0.00148 | 86.79 +0.48 −0.35 | 0.563 +0.043 −0.062 | 10.07 +0.42 −0.35 | 3.163 +0.038 −0.039 | 14196 +301 −352 | ok, 14 windows |

**All missions on one line:** 14 times over 4.0 yr; T0 2459492.543765 ± 0.000352, P 4.29864686 ± 2.5e-6 d; χ²ᵣ 0.3888, scatter 1.115 min (median error 1.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): -143.4 ± 421 ms/yr (ΔBIC 2.523).

![O − C of HATS-25 b](figures/HATS-25_b_oc.svg)

![HATS-25 b folded, TESS](figures/HATS-25_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-25 b subtracted; 46,387 points over 1465.91 d, white noise 4488 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.34. Listed: 31.91207 d (3367 ppm, SNR 8.785, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.69366 d | 3573 | 2.91 | 8.818 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |
| 37.60452 d | 3573 | 2.91 | 8.818 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (5241 and 1647 ppm): an eclipsing binary at 75.2090 d?) |
| 31.91207 d | 3367 | 2.95 | 8.785 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 22, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (1679 and 5196 ppm): an eclipsing binary at 63.8241 d?) |
| 30.5824 d | 3367 | 2.95 | 8.785 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 23, 3.3σ; another planet's transit or a gap's edge?)) |
| 29.3591 d | 3367 | 2.95 | 8.785 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 24, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (1679 and 5196 ppm): an eclipsing binary at 58.7182 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

