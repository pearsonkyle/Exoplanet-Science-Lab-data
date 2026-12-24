# HATS-70

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98545929 | 8 | 30 min, 2 min | 110,277 | 2458492 to 2461345 |

## HATS-70 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 96 | 81 | 6.81 | 0.06420 +0.00064 −0.00070 | 88.13 +1.30 −1.88 | 0.135 +0.129 −0.094 | 4.13 +0.05 −0.09 | 3.726 +0.026 −0.023 | 4122 +83 −89 | ok, 81 windows |

**All missions on one line:** 81 times over 7.8 yr; T0 2460214.407121 ± 0.000604, P 1.88824015 ± 1.4e-6 d; χ²ᵣ 1.494, scatter 12.01 min (median error 6.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): -77.33 ± 146 ms/yr (ΔBIC 3.977).

![O − C of HATS-70 b](figures/HATS-70_b_oc.svg)

![HATS-70 b folded, TESS](figures/HATS-70_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-70 b subtracted; 109,572 points over 2853.58 d, white noise 4804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8142621 d | 778.2 | 1.47 | 12.31 | 221 | unstable |
| 1.628521 d | 707.4 | 1.98 | 9.267 | 111 | residue (secondary eclipse at phase 0.499, 85% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 0.5841435 d | 463.8 | 1.46 | 8.561 | 299 | threshold (secondary eclipse at phase 0.746, 93% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 0.730327 d | 515.2 | 1.43 | 8.492 | 242 | threshold |
| 1.221397 d | 872.9 | 0.831 | 8.349 | 128 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)
