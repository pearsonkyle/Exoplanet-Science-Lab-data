# K2-162

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 94892940 | 2 | 2 min | 26,347 | 2459553 to 2460799 |
| K2 | ktwo201390048 | 1 | 29 min | 2,401 | 2457583 to 2457652 |

## K2-162 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.06) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 6 | 6.71 | 0.01925 +0.00074 −0.00076 | 89.08 +0.32 −0.21 | 0.395 +0.086 −0.137 | 24.81 +0.38 −0.43 | 2.737 +0.123 −0.105 | 371 +29 −29 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.06; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457631.193341 ± 0.001500, P 9.45703506 ± 8.0e-4 d; χ²ᵣ 0.7379, scatter 3.672 min (median error 6.71 min). No flag.

![O − C of K2-162 b](figures/K2-162_b_oc.svg)

![K2-162 b folded, K2](figures/K2-162_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-162 b subtracted; 26,212 points over 1245.3 d, white noise 2195 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.483439 d | 583.2 | 4.43 | 6.584 | 6 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 189, 4.5σ; another planet's transit or a gap's edge?)) |
| 6.809572 d | 691.5 | 3.79 | 6.512 | 6 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 180, 4.0σ; another planet's transit or a gap's edge?)) |
| 8.189868 d | 910 | 2.53 | 6.477 | 5 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 149, 3.4σ; another planet's transit or a gap's edge?)) |
| 9.715779 d | 609.9 | 5.04 | 6.434 | 5 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 126, 4.3σ; another planet's transit or a gap's edge?)) |
| 5.345832 d | 520 | 4.02 | 6.069 | 7 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 229, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-162 b subtracted; 2,335 points over 69.0185 d, white noise 70.55 ppm; periods 0.5 to 33.602 d; the periodogram's noise floor is SNR 3.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.512014 d | 1307 | 0.194 | 11.61 | 0 |  (0 transits with data) |
| 15.02717 d | 1147 | 0.413 | 11.58 | 0 |  (0 transits with data) |
| 6.076403 d | 1140 | 0.169 | 11.44 | 0 |  (0 transits with data) |
| 7.677136 d | 1136 | 0.215 | 11.4 | 0 |  (0 transits with data) |
| 22.53414 d | 1210 | 1.66 | 11.34 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

