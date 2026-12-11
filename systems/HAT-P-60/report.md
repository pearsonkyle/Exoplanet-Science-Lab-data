# HAT-P-60

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 354469661 | 3 | 30 min, 2 min | 33,700 | 2458791 to 2460636 |

## HAT-P-60 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 13 | 0.762 | 0.07899 +0.00027 −0.00029 | 83.93 +0.15 −0.14 | 0.654 +0.009 −0.010 | 6.19 +0.06 −0.06 | 5.126 +0.014 −0.014 | 6239 +42 −45 | ok, 13 windows |

**All missions on one line:** 13 times over 5.0 yr; T0 2460053.498635 ± 0.000186, P 4.79477361 ± 1.7e-6 d; χ²ᵣ 1.353, scatter 0.8877 min (median error 0.762 min). No flag.

No period stands out in the O − C.

Period change (not significant): -114.9 ± 152 ms/yr (ΔBIC 1.792).

![O − C of HAT-P-60 b](figures/HAT-P-60_b_oc.svg)

![HAT-P-60 b folded, TESS](figures/HAT-P-60_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-60 b subtracted; 33,484 points over 1845.3 d, white noise 657.2 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.008063 d | 260.2 | 2.53 | 5.227 | 11 | unstable (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?)) |
| 5.760277 d | 286.8 | 1.73 | 5.169 | 9 | unstable (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?)) |
| 3.586093 d | 226.9 | 1.37 | 5.102 | 18 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?)) |
| 1.604583 d | 147.7 | 1.14 | 4.958 | 39 | alias (one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?)) |
| 1.924143 d | 161.9 | 1.2 | 4.817 | 28 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

