# Kepler-702

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138430864 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006291653 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-702 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| Kepler | 129 | 129 | 1.17 | 0.09964 +0.00052 −0.00057 | 88.19 +0.05 −0.05 | 0.762 +0.011 −0.011 | 24.17 +0.38 −0.38 | 2.638 +0.014 −0.012 | 9929 +104 −112 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 129 times over 4.0 yr; T0 2455683.205324 ± 0.000080, P 10.52629389 ± 2.0e-6 d; χ²ᵣ 1.225, scatter 1.341 min (median error 1.17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 129.9 ± 332 ms/yr (ΔBIC 4.672).

![O − C of Kepler-702 b](figures/Kepler-702_b_oc.svg)

**Velocities:** no velocities.

![Kepler-702 b folded, Kepler](figures/Kepler-702_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-702 b subtracted; 36,397 points over 52.6538 d, white noise 41440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.28484 d | 34740 | 0.551 | 5.588 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 0.6783732 d | 6448 | 0.728 | 5.154 | 75 | candidate |
| 3.264533 d | 14540 | 0.6 | 4.864 | 16 | candidate |
| 4.999981 d | 24440 | 0.341 | 4.838 | 10 | candidate |
| 7.148779 d | 14140 | 1.22 | 4.834 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-702 b subtracted; 64,635 points over 1459.45 d, white noise 390.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5667735 d | 39.07 | 5.7 | 14.72 | 2375 | threshold |
| 1.133505 d | 47.76 | 4.66 | 11.53 | 1192 | alias (secondary eclipse at phase 0.542, 77% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 2.833815 d | 66.51 | 4.16 | 9.551 | 473 | threshold |
| 1.700259 d | 44.98 | 4.91 | 9.075 | 791 | alias (secondary eclipse at phase 0.341, 90% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 2.266934 d | 56.39 | 3.5 | 8.349 | 596 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

