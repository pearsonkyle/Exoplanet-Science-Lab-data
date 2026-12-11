# HATS-34

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 355703913 | 10 | 2 min | 157,050 | 2458325 to 2461233 |

## HATS-34 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | 96 | 3.68 | 0.12757 +0.00666 −0.00480 | 82.83 +0.16 −0.18 | 0.902 +0.013 −0.012 | 7.23 +0.09 −0.09 | 1.519 +0.027 −0.025 | 16274 +1744 −1202 | ok, 96 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 96 times over 8.0 yr; T0 2460392.247637 ± 0.000268, P 2.10615911 ± 5.1e-7 d; χ²ᵣ 1.099, scatter 3.838 min (median error 3.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): 78.97 ± 57.6 ms/yr (ΔBIC 2.5).

![O − C of HATS-34 b](figures/HATS-34_b_oc.svg)

![HATS-34 b folded, TESS](figures/HATS-34_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-34 b subtracted; 156,287 points over 2907.49 d, white noise 7044 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.31055 d | 3207 | 2.27 | 6.227 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 80.59593 d | 2977 | 2.27 | 5.716 | 4 | candidate |
| 77.91518 d | 4133 | 1.91 | 5.714 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 48.88883 d | 2285 | 1.72 | 5.57 | 7 | candidate |
| 47.97399 d | 3550 | 1.45 | 5.477 | 4 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

