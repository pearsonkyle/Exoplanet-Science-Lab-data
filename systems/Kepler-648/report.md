# Kepler-648

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164560223 | 9 | 30 min, 10 min, 3 min, 2 min | 61,743 | 2458683 to 2460559 |
| Kepler | kplr008802165 | 16 | 29 min, 59 s | 99,212 | 2454965 to 2456424 |

## Kepler-648 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | 73 | 6.26 | 0.02810 +0.00025 −0.00024 | 89.80 +0.14 −0.18 | 0.097 +0.085 −0.068 | 28.48 +0.30 −0.37 | 4.774 +0.041 −0.036 | 790 +14 −14 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 73 times over 4.0 yr; T0 2455731.514371 ± 0.000680, P 17.42116955 ± 2.9e-5 d; χ²ᵣ 2.026, scatter 8.516 min (median error 6.26 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2230 ± 4980 ms/yr (ΔBIC 3.884).

![O − C of Kepler-648 b](figures/Kepler-648_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-648 b folded, Kepler](figures/Kepler-648_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-648 b subtracted; 61,395 points over 1875.84 d, white noise 6323 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.38822 d | 47840 | 0.522 | 9.565 | 0 |  (0 transits with data) |
| 83.85427 d | 7919 | 1.63 | 7.689 | 3 | candidate |
| 85.45571 d | 9674 | 1.25 | 7.591 | 2 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 13, 4.6σ; another planet's transit or a gap's edge?)) |
| 80.13695 d | 7472 | 1.77 | 7.435 | 3 | alias (single event: one transit carries 50% of the SNR²) |
| 73.01781 d | 6609 | 1.77 | 7.401 | 4 | alias (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-648 b subtracted; 98,888 points over 1459.45 d, white noise 168.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.57072 d | 54.75 | 4.37 | 7.013 | 82 | alias |
| 78.02724 d | 131.1 | 3.76 | 6.865 | 17 | candidate (one transit deviates (epoch 5, -2.8σ; another planet's transit or a gap's edge?)) |
| 3.173451 d | 34.72 | 1.8 | 5.503 | 379 | alias |
| 6.347528 d | 23.45 | 5.41 | 5.252 | 194 | alias |
| 3.68374 d | 22.48 | 3.34 | 4.859 | 340 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

