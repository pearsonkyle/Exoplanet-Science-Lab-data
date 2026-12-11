# K2-118

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293496724 | 4 | 2 min | 62,734 | 2459500 to 2460286 |
| K2 | ktwo211680698 | 2 | 29 min | 5,540 | 2457140 to 2458302 |

## K2-118 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 9.42 | 0.43698 +0.23312 −0.21494 | 86.79 +1.16 −1.30 | 3.220 +1.445 −1.178 | 71.50 +5.43 −4.36 | 0.000 +0.000 −0.000 | 190950 +258079 −141648 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 3 times over 3.1 yr; T0 2457567.836990 ± 0.017000, P 50.92058542 ± 1.7e-3 d; χ²ᵣ 20.74, scatter 36.74 min (median error 9.42 min). No flag.

![O − C of K2-118 b](figures/K2-118_b_oc.svg)

![K2-118 b folded, K2](figures/K2-118_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-118 b subtracted; 62,517 points over 785.18 d, white noise 8017 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.65154 d | 3320 | 4.22 | 6.583 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 24.86853 d | 3374 | 2.85 | 6.547 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 25.24614 d | 3507 | 2.33 | 6.539 | 4 | alias (single event: one transit carries 55% of the SNR²) |
| 19.75858 d | 2821 | 2.87 | 6.513 | 5 | candidate (single event: one transit carries 56% of the SNR²) |
| 16.11718 d | 4985 | 0.722 | 6.314 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-118 b subtracted; 5,419 points over 1162.71 d, white noise 184.2 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 7.99. Listed: 70.25351 d (2276 ppm, SNR 32.15, 2 transits); 36.60367 d (2038 ppm, SNR 23.39, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.25351 d | 2276 | 3.65 | 32.15 | 2 | threshold (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 16, -3.6σ; another planet's transit or a gap's edge?)) |
| 62.44757 d | 2276 | 3.65 | 32.15 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 18, -3.6σ; another planet's transit or a gap's edge?)) |
| 56.20281 d | 2276 | 3.65 | 32.15 | 2 | unstable (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 20, -3.6σ; another planet's transit or a gap's edge?)) |
| 51.09346 d | 2276 | 3.65 | 32.15 | 2 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 22, -3.6σ; another planet's transit or a gap's edge?)) |
| 46.83568 d | 2276 | 3.65 | 32.15 | 2 | unstable (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 24, -3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

