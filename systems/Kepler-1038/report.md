# Kepler-1038

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008257205 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1038 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 7.77 | 0.04052 +0.00128 −0.00116 | 89.67 +0.05 −0.05 | 0.799 +0.038 −0.051 | 136.98 +12.87 −11.81 | 5.527 +0.150 −0.134 | 1642 +106 −93 | ok, 9 windows |

**All missions on one line:** 9 times over 3.3 yr; T0 2455578.225393 ± 0.002420, P 148.46013321 ± 9.8e-4 d; χ²ᵣ 1.813, scatter 9.603 min (median error 7.77 min). No flag.

Period change (not significant): 152200 ± 183000 ms/yr (ΔBIC 0.9432).

![O − C of Kepler-1038 b](figures/Kepler-1038_b_oc.svg)

![Kepler-1038 b folded, Kepler](figures/Kepler-1038_b_kepler_fold.svg)

## Kepler-1038 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 190 | folded (SNR 14) | — | 0.01384 +0.00068 −0.00068 | 88.35 +0.73 −0.56 | 0.534 +0.118 −0.206 | 18.47 +1.97 −1.69 | 2.546 +0.090 −0.118 | 192 +19 −18 | ok, 173 windows |

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455696.03085 ± 0.00215, P 7.1276325 ± 0.0000363 d, 182 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1038 c folded, Kepler](figures/Kepler-1038_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1038 b, Kepler-1038 c subtracted; 64,579 points over 1459.43 d, white noise 354.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.35091 d | 330.8 | 1.57 | 6.411 | 19 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 5, 4.9σ; another planet's transit or a gap's edge?)) |
| 1.058973 d | 88.96 | 0.264 | 5.647 | 0 |  (0 transits with data) |
| 0.7588943 d | 47.82 | 0.569 | 5.262 | 0 |  (0 transits with data) |
| 5.229094 d | 109.3 | 0.744 | 5.228 | 0 |  (0 transits with data) |
| 2.227667 d | 59.64 | 1.03 | 5.166 | 53 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

