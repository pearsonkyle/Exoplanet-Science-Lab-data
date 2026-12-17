# Kepler-856

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159054620 | 9 | 2 min | 151,069 | 2459391 to 2460559 |
| Kepler | kplr009643874 | 14 | 29 min | 54,963 | 2455185 to 2456424 |

## Kepler-856 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 11.6) | — | 0.10497 +0.00518 −0.00554 | 87.40 +0.35 −0.32 | 0.708 +0.055 −0.067 | 15.60 +0.96 −0.85 | 3.341 +0.143 −0.138 | 11020 +1114 −1132 | ok, 27 windows |
| Kepler | 142 | 142 | 1.52 | 0.09135 +0.00079 −0.00094 | 87.57 +0.17 −0.14 | 0.689 +0.022 −0.028 | 16.22 +0.51 −0.41 | 3.206 +0.021 −0.023 | 8346 +145 −170 | ok, 142 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459977.66972 ± 0.00259, P 8.0277806 ± 0.0000617 d, 9640 ppm in the fold.

**All missions on one line:** 142 times over 3.4 yr; T0 2455827.358223 ± 0.000098, P 8.02768126 ± 2.2e-6 d; χ²ᵣ 1.22, scatter 1.706 min (median error 1.52 min). No flag.

No period stands out in the O − C.

Period change (not significant): 330.6 ± 440 ms/yr (ΔBIC 4.269).

![O − C of Kepler-856 b](figures/Kepler-856_b_oc.svg)

**Velocities:** no velocities.

![Kepler-856 b folded, TESS](figures/Kepler-856_b_tess_fold.svg)

![Kepler-856 b folded, Kepler](figures/Kepler-856_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-856 b subtracted; 150,374 points over 1168.55 d, white noise 35100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.66161 d | 17630 | 6.12 | 8.319 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 93.72285 d | 14940 | 7.22 | 7.672 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 62.4819 d | 14940 | 7.22 | 7.672 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 46.8638 d | 11820 | 7.22 | 7.494 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 44.60915 d | 18560 | 2.05 | 7.269 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-856 b subtracted; 54,807 points over 1238.54 d, white noise 446.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.54182 d | 245.2 | 0.243 | 5.426 | 0 |  (0 transits with data) |
| 3.048992 d | 174.1 | 0.293 | 5.297 | 0 |  (0 transits with data) |
| 5.009458 d | 107.5 | 1.15 | 4.93 | 68 | candidate |
| 2.825208 d | 104.4 | 0.658 | 4.869 | 0 |  (0 transits with data) |
| 0.934704 d | 74.95 | 0.421 | 4.865 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

