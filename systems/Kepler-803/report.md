# Kepler-803

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268608781 | 9 | 30 min, 10 min, 2 min | 85,443 | 2458683 to 2460559 |
| Kepler | kplr008583696 | 16 | 29 min, 59 s | 114,974 | 2454965 to 2456424 |

## Kepler-803 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | 22 | 5.2 | 0.03223 +0.00028 −0.00035 | 89.25 +0.07 −0.07 | 0.641 +0.032 −0.037 | 48.89 +1.91 −1.82 | 6.358 +0.054 −0.050 | 1039 +18 −22 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.7 yr; T0 2455704.642785 ± 0.000831, P 50.28638691 ± 1.0e-4 d; χ²ᵣ 1.409, scatter 6.311 min (median error 5.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -22710 ± 17600 ms/yr (ΔBIC 0.7327).

![O − C of Kepler-803 b](figures/Kepler-803_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-803 b folded, Kepler](figures/Kepler-803_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-803 b subtracted; 85,039 points over 1875.84 d, white noise 7462 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.34247 d | 10430 | 1.18 | 7.823 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 42.13608 d | 9165 | 1.28 | 7.025 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 77.04485 d | 9086 | 1.51 | 7.007 | 3 | alias (single event: one transit carries 64% of the SNR²) |
| 85.05708 d | 9576 | 1.28 | 6.979 | 3 | alias (single event: one transit carries 72% of the SNR²) |
| 81.84051 d | 9601 | 1.39 | 6.704 | 2 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-803 b subtracted; 114,666 points over 1459.45 d, white noise 167.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.95038 d | 77.68 | 1.9 | 5.805 | 50 | candidate |
| 7.160172 d | 52.46 | 1.14 | 5.717 | 51 | candidate |
| 40.84746 d | 99.24 | 1.87 | 5.564 | 30 | alias |
| 18.58839 d | 75.28 | 1.33 | 5.423 | 46 | alias |
| 1.08492 d | 33.73 | 0.379 | 5.4 | 33 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

