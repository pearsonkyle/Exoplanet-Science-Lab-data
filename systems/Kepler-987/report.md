# Kepler-987

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159050004 | 3 | 2 min | 47,214 | 2460480 to 2460559 |
| Kepler | kplr009520838 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-987 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 9.05 | 0.03532 +0.00068 −0.00071 | 89.66 +0.05 −0.04 | 0.628 +0.044 −0.059 | 104.36 +5.65 −4.47 | 6.341 +0.097 −0.106 | 1248 +49 −50 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.7 yr; T0 2455671.989452 ± 0.002290, P 105.30349510 ± 5.5e-4 d; χ²ᵣ 1.728, scatter 11.99 min (median error 9.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): -119300 ± 88100 ms/yr (ΔBIC -0.604).

![O − C of Kepler-987 b](figures/Kepler-987_b_oc.svg)

**Velocities:** no velocities.

![Kepler-987 b folded, Kepler](figures/Kepler-987_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-987 b subtracted; 46,947 points over 79.3181 d, white noise 22810 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8668327 d | 7225 | 0.197 | 6.057 | 79 | candidate |
| 4.839529 d | 9034 | 0.599 | 5.793 | 15 | candidate |
| 3.338999 d | 9714 | 0.408 | 5.729 | 19 | candidate |
| 1.118149 d | 4432 | 0.58 | 5.472 | 58 | candidate |
| 3.436432 d | 8577 | 0.527 | 5.432 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-987 b subtracted; 64,549 points over 1459.45 d, white noise 302 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.96444 d | 230 | 2.13 | 6.547 | 24 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 17, 6.5σ; another planet's transit or a gap's edge?)) |
| 81.18904 d | 182.6 | 4.1 | 6.418 | 18 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 11, 7.8σ; another planet's transit or a gap's edge?)) |
| 47.76378 d | 139 | 4.04 | 6.35 | 30 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 20, 8.2σ; another planet's transit or a gap's edge?)) |
| 71.64201 d | 260.6 | 1.86 | 6.316 | 19 | candidate |
| 89.34385 d | 158.8 | 5.4 | 6.121 | 16 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 10, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.3σ (92 and 263 ppm): an eclipsing binary at 178.6877 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

