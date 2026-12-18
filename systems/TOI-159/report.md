# TOI-159

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394657039 | 14 | 30 min, 2 min | 184,768 | 2458325 to 2460907 |

## TOI-159 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | 90 | 0.742 | — | — | — | — | — | — | no posterior, 90 windows |

TESS fit: The sampler stopped (time limit reached) with 2.6 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 90 times over 7.1 yr; T0 2459845.061880 ± 0.000066, P 3.76283947 ± 2.9e-7 d; χ²ᵣ 1.242, scatter 1.923 min (median error 0.742 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6.569 ± 26.9 ms/yr (ΔBIC 4.426).

![O − C of TOI-159 b](figures/TOI-159_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-159 b subtracted; 183,970 points over 2581.66 d, white noise 1241 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9529152 d | 222.6 | 8.48 | 12.32 | 357 | threshold |
| 0.9279402 d | 150 | 9.92 | 9.134 | 372 | alias (one transit deviates (epoch 2728, -4.3σ; another planet's transit or a gap's edge?)) |
| 1.9058 d | 216.6 | 9.21 | 8.807 | 181 | alias (secondary eclipse at phase 0.503, 95% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 0.9025206 d | 151.5 | 8.01 | 8.392 | 382 | threshold |
| 0.9116076 d | 126 | 9.46 | 7.555 | 378 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, TESS](figures/residual_tess.svg)

