# HATS-47

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158297421 | 5 | 2 min | 74,435 | 2458657 to 2461205 |

## HATS-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 27 | 2.46 | 0.17880 +0.00237 −0.00223 | 86.94 +0.09 −0.08 | 0.750 +0.015 −0.018 | 14.03 +0.14 −0.14 | 1.948 +0.025 −0.026 | 31968 +854 −792 | ok, 27 windows |

**All missions on one line:** 27 times over 7.0 yr; T0 2460154.471751 ± 0.000339, P 3.92280653 ± 1.4e-6 d; χ²ᵣ 0.8673, scatter 2.352 min (median error 2.46 min). No flag.

No period stands out in the O − C.

Period change (not significant): -79.57 ± 145 ms/yr (ΔBIC 2.995).

![O − C of HATS-47 b](figures/HATS-47_b_oc.svg)

![HATS-47 b folded, TESS](figures/HATS-47_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-47 b subtracted; 74,090 points over 2547.23 d, white noise 12040 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 7.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.47272 d | 6985 | 5.45 | 9.531 | 3 | alias (one transit deviates (epoch -1, 3.7σ; another planet's transit or a gap's edge?)) |
| 58.81936 d | 7271 | 5.01 | 9.436 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 52.09715 d | 7271 | 5.01 | 9.436 | 2 | untested (single event: one transit carries 59% of the SNR²) |
| 40.52001 d | 7271 | 5.01 | 9.436 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 37.21225 d | 7271 | 5.01 | 9.436 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

