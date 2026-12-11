# HATS-13

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 289793076 | 5 | 2 min | 78,480 | 2458325 to 2460907 |

## HATS-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | 36 | 2.15 | 0.14097 +0.00188 −0.00172 | 88.75 +0.73 −0.57 | 0.218 +0.091 −0.125 | 9.95 +0.17 −0.20 | 2.621 +0.020 −0.022 | 19873 +532 −481 | ok, 36 windows |

**All missions on one line:** 36 times over 7.1 yr; T0 2459737.481261 ± 0.000256, P 3.04405321 ± 7.6e-7 d; χ²ᵣ 1.063, scatter 2.363 min (median error 2.15 min). No flag.

No period stands out in the O − C.

Period change (not significant): -104.4 ± 78.2 ms/yr (ΔBIC 1.686).

![O − C of HATS-13 b](figures/HATS-13_b_oc.svg)

![HATS-13 b folded, TESS](figures/HATS-13_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-13 b subtracted; 78,066 points over 2581.79 d, white noise 8278 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 7.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.27998 d | 19800 | 2.75 | 19.01 | 2 | untested (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?)) |
| 71.09776 d | 19800 | 2.75 | 19.01 | 2 | untested (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?)) |
| 67.35577 d | 19800 | 2.75 | 19.01 | 2 | untested (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?)) |
| 63.98799 d | 19800 | 2.75 | 19.01 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?)) |
| 59.52371 d | 19790 | 2.75 | 19 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 9.3σ (28561 and 9307 ppm): an eclipsing binary at 119.0474 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

