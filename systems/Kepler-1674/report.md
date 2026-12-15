# Kepler-1674

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271256817 | 1 | 2 min | 17,717 | 2460507 to 2460533 |
| Kepler | kplr009030537 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1674 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 20 | 13.8 | 0.03398 +0.00087 −0.00097 | 89.68 +0.13 −0.10 | 0.443 +0.111 −0.164 | 80.00 +5.06 −4.88 | 5.580 +0.127 −0.117 | 1155 +60 −65 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455574.461799 ± 0.001920, P 62.56134415 ± 3.0e-4 d; χ²ᵣ 0.9171, scatter 12.16 min (median error 13.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 32150 ± 49300 ms/yr (ΔBIC 2.571).

![O − C of Kepler-1674 b](figures/Kepler-1674_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1674 b folded, Kepler](figures/Kepler-1674_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1674 b subtracted; 17,616 points over 26.5849 d, white noise 42020 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.523003 d | 20870 | 0.468 | 4.671 | 10 | candidate |
| 3.910982 d | 10240 | 2.19 | 4.637 | 7 | candidate |
| 11.73357 d | 17940 | 2.35 | 4.499 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 12.44889 d | 30100 | 1.02 | 4.466 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 4.688423 d | 21560 | 0.98 | 4.411 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1674 b subtracted; 64,564 points over 1459.45 d, white noise 480.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.70381 d | 304.2 | 1.13 | 6.198 | 13 | candidate |
| 53.75494 d | 340.5 | 1.44 | 5.821 | 22 | candidate |
| 1.621883 d | 133.6 | 0.31 | 5.773 | 0 |  (0 transits with data) |
| 29.87886 d | 282.2 | 1.25 | 5.671 | 24 | candidate |
| 4.895071 d | 143.7 | 0.746 | 5.602 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

