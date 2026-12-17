# Kepler-581

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184009313 | 4 | 2 min | 72,717 | 2460313 to 2460559 |
| Kepler | kplr005461440 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-581 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 21 | 14.8 | 0.02370 +0.00047 −0.00048 | 89.88 +0.08 −0.12 | 0.111 +0.109 −0.078 | 54.55 +0.99 −1.29 | 5.768 +0.107 −0.101 | 562 +23 −22 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.9 yr; T0 2455681.965987 ± 0.003030, P 40.60680714 ± 3.0e-4 d; χ²ᵣ 1.886, scatter 19.09 min (median error 14.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 56160 ± 48500 ms/yr (ΔBIC 0.516).

![O − C of Kepler-581 b](figures/Kepler-581_b_oc.svg)

**Velocities:** no velocities.

![Kepler-581 b folded, Kepler](figures/Kepler-581_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-581 b subtracted; 72,377 points over 246.345 d, white noise 20520 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.50949 d | 49680 | 0.424 | 8.22 | 2 | unstable (single event: one transit carries 78% of the SNR²) |
| 23.91198 d | 28630 | 0.419 | 7.271 | 4 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 9, 4.0σ; another planet's transit or a gap's edge?)) |
| 20.4582 d | 15130 | 1.02 | 6.499 | 5 | alias (one transit deviates (epoch 11, 2.6σ; another planet's transit or a gap's edge?)) |
| 27.15351 d | 10680 | 2.52 | 5.993 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 20.10765 d | 10600 | 1.74 | 5.911 | 5 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-581 b subtracted; 51,602 points over 1459.45 d, white noise 266.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.49047 d | 160.2 | 1.22 | 5.668 | 22 | candidate |
| 19.98624 d | 136 | 1.34 | 5.614 | 40 | candidate (one transit deviates (epoch 55, 6.3σ; another planet's transit or a gap's edge?)) |
| 19.56072 d | 115.1 | 1.77 | 5.401 | 53 | candidate |
| 3.781506 d | 81.41 | 0.671 | 5.314 | 0 |  (0 transits with data) |
| 23.5699 d | 113.9 | 2.05 | 5.281 | 46 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

