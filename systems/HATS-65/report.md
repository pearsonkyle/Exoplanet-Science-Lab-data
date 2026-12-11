# HATS-65

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169504920 | 1 | 2 min | 15,622 | 2460803 to 2460828 |

## HATS-65 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 1.52 | 0.11214 +0.00104 −0.00113 | 84.82 +0.26 −0.25 | 0.672 +0.020 −0.021 | 7.45 +0.15 −0.14 | 2.838 +0.032 −0.028 | 12575 +233 −253 | ok, 7 windows |

**All missions on one line:** 7 times over 0.1 yr; T0 2460815.535205 ± 0.000664, P 3.10527235 ± 2.7e-4 d; χ²ᵣ 2.687, scatter 2.16 min (median error 1.52 min). No flag.

![O − C of HATS-65 b](figures/HATS-65_b_oc.svg)

![HATS-65 b folded, TESS](figures/HATS-65_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-65 b subtracted; 15,551 points over 25.0658 d, white noise 3218 ppm; periods 0.5 to 12.533 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.638876 d | 489 | 2.84 | 4.627 | 15 | alias |
| 0.815709 d | 376 | 2.45 | 4.485 | 27 | alias |
| 2.660197 d | 378.6 | 6.56 | 4.396 | 9 | unstable |
| 2.03283 d | 731.8 | 1.52 | 4.344 | 11 | candidate |
| 1.221302 d | 503.3 | 1.85 | 4.331 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

