# Kepler-640

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272180958 | 8 | 30 min, 10 min, 2 min | 83,974 | 2458683 to 2460559 |
| Kepler | kplr006707835 | 16 | 29 min, 59 s | 99,214 | 2454965 to 2456424 |

## Kepler-640 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | 54 | 7.84 | 0.02359 +0.00039 −0.00037 | 89.02 +0.10 −0.11 | 0.603 +0.041 −0.044 | 35.05 +1.36 −1.26 | 3.998 +0.068 −0.054 | 557 +19 −18 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 54 times over 3.9 yr; T0 2455696.829125 ± 0.001020, P 22.24814750 ± 5.3e-5 d; χ²ᵣ 1.881, scatter 12.63 min (median error 7.84 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -14020 ± 9160 ms/yr (ΔBIC -0.4133).

![O − C of Kepler-640 b](figures/Kepler-640_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-640 b folded, Kepler](figures/Kepler-640_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-640 b subtracted; 83,576 points over 1875.84 d, white noise 6411 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.04421 d | 8799 | 5.81 | 7.828 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (6014 and 18300 ppm): an eclipsing binary at 102.0884 d?) |
| 87.05577 d | 9531 | 4.15 | 7.736 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 79.84152 d | 12770 | 0.827 | 7.42 | 2 | candidate |
| 65.2916 d | 9127 | 3.2 | 7.186 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 74.62287 d | 9566 | 2.94 | 6.523 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-640 b subtracted; 98,881 points over 1459.45 d, white noise 149.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.08342 d | 110.5 | 0.435 | 5.568 | 2 | candidate |
| 2.769686 d | 30.51 | 0.939 | 5.183 | 9 | candidate |
| 14.7297 d | 36.51 | 3.03 | 4.898 | 88 | alias |
| 6.891307 d | 40.67 | 1.13 | 4.861 | 54 | alias |
| 5.760632 d | 36.5 | 1.2 | 4.854 | 92 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

