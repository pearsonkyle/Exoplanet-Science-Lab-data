# HATS-61

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 44745133 | 7 | 30 min, 2 min | 70,393 | 2458411 to 2461345 |

## HATS-61 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 15 | 9.8 | 0.06501 +0.00131 −0.00132 | 87.12 +0.28 −0.23 | 0.513 +0.036 −0.044 | 10.21 +0.15 −0.15 | 5.474 +0.109 −0.094 | 4226 +172 −170 | ok, 15 windows |

**All missions on one line:** 15 times over 8.0 yr; T0 2460268.616569 ± 0.002170, P 7.81796233 ± 1.3e-5 d; χ²ᵣ 1.398, scatter 11.46 min (median error 9.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1641 ± 2060 ms/yr (ΔBIC 1.825).

![O − C of HATS-61 b](figures/HATS-61_b_oc.svg)

![HATS-61 b folded, TESS](figures/HATS-61_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-61 b subtracted; 69,502 points over 2934.31 d, white noise 4578 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 7.34. Listed: 78.46687 d (4749 ppm, SNR 11.53, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.71767 d | 54180 | 8.92 | 55.08 | 1 | threshold (1 transit with data) |
| 41.57458 d | 58300 | 7.41 | 54.03 | 1 | alias (1 transit with data; odd/even depths differ by 40.3σ (15 and 56333 ppm): an eclipsing binary at 83.1492 d?) |
| 14.13401 d | 59780 | 7.23 | 53.2 | 1 |  (1 transit with data) |
| 85.76641 d | 59320 | 5.84 | 51.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 34, -4.3σ; another planet's transit or a gap's edge?)) |
| 76.73837 d | 59320 | 5.84 | 51.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 38, -4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

