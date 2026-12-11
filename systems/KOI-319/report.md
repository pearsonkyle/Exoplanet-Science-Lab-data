# KOI-319

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159303995 | 9 | 30 min, 10 min, 2 min | 77,675 | 2458683 to 2460533 |
| Kepler | kplr008684730 | 24 | 29 min, 59 s | 532,363 | 2454954 to 2456424 |

## KOI-319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 13 | 0.04633 +0.00222 −0.00196 | 88.25 +0.10 −0.09 | 0.889 +0.014 −0.015 | 29.07 +1.33 −1.12 | 6.684 +0.195 −0.193 | 2147 +211 −178 | ok, 6 windows |
| Kepler | 25 | 25 | 2.01 | 0.04707 +0.00042 −0.00039 | 88.19 +0.04 −0.04 | 0.909 +0.004 −0.005 | 28.82 +0.49 −0.50 | 6.359 +0.033 −0.032 | 2215 +39 −36 | ok, 25 windows |

**All missions on one line:** 31 times over 15.0 yr; T0 2455748.043930 ± 0.001110, P 46.15120900 ± 1.0e-4 d; χ²ᵣ 16.79, scatter 10.51 min (median error 2.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 307.06 d, half-amplitude 13.03 ± 0.641 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 5.23e-10.

![O − C of KOI-319 b](figures/KOI-319_b_oc.svg)

![KOI-319 b folded, TESS](figures/KOI-319_b_tess_fold.svg)

![KOI-319 b folded, Kepler](figures/KOI-319_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-319 b subtracted; 77,215 points over 1849.75 d, white noise 1282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.82409 d | 1493 | 6.51 | 6.763 | 3 | alias |
| 92.42634 d | 1521 | 5.99 | 6.623 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 70.15975 d | 925.6 | 5.99 | 6.186 | 3 | unstable |
| 87.69996 d | 1152 | 5.99 | 5.963 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 58.46664 d | 1152 | 5.99 | 5.963 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-319 b subtracted; 530,473 points over 1470.43 d, white noise 86.63 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.65296 d | 70.05 | 2.73 | 7.424 | 28 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 9.9) |
| 12.76438 d | 48.78 | 1.19 | 6.602 | 51 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 115, 17.6σ; another planet's transit or a gap's edge?)) |
| 3.24706 d | 27.97 | 0.889 | 6.445 | 105 | alias (one transit deviates (epoch 195, 3.4σ; another planet's transit or a gap's edge?)) |
| 70.26571 d | 50.17 | 8.66 | 6.421 | 16 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 20, 14.1σ; another planet's transit or a gap's edge?)) |
| 15.84607 d | 43.72 | 1.77 | 6.217 | 68 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 92, 14.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

