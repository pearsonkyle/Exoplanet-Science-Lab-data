# EPIC 212737443

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212737443 | 1 | 29 min | 3,375 | 2457218 to 2457296 |

## EPIC 212737443 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 6 | 6 | 13 | 0.03633 +0.00112 −0.00115 | 89.79 +0.15 −0.20 | 0.106 +0.104 −0.075 | 29.61 +0.89 −0.81 | 3.598 +0.105 −0.105 | 1320 +83 −82 | ok, 6 windows |

**All missions on one line:** 6 times over 0.2 yr; T0 2457248.541336 ± 0.004690, P 13.60999372 ± 3.0e-3 d; χ²ᵣ 1.967, scatter 13.06 min (median error 13 min). No flag.

![O − C of EPIC 212737443 b](figures/EPIC_212737443_b_oc.svg)

![EPIC 212737443 b folded, K2](figures/EPIC_212737443_b_k2_fold.svg)

## EPIC 212737443 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 21.2 | 0.04069 +0.00309 −0.00291 | 89.53 +0.06 −0.05 | 0.736 +0.069 −0.081 | 90.15 +3.84 −3.65 | 4.088 +0.358 −0.386 | 1656 +261 −228 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![EPIC 212737443 c folded, K2](figures/EPIC_212737443_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** EPIC 212737443 b, EPIC 212737443 c subtracted; 3,285 points over 78.3968 d, white noise 298.7 ppm; periods 0.5 to 39.198 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.18527 d | 4205 | 0.81 | 11.37 | 0 |  (0 transits with data) |
| 33.00531 d | 2588 | 3.31 | 10.83 | 1 | alias (1 transit with data) |
| 17.59922 d | 2699 | 0.899 | 10.51 | 0 | alias (0 transits with data) |
| 26.06179 d | 2169 | 1.22 | 10.33 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 2, -3.2σ; another planet's transit or a gap's edge?)) |
| 8.252332 d | 1505 | 0.759 | 9.47 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

