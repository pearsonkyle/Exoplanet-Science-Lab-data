# Kepler-986

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275494853 | 10 | 30 min, 10 min, 2 min | 91,438 | 2458683 to 2460559 |
| Kepler | kplr007286173 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-986 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 25 | 9.25 | 0.02387 +0.00040 −0.00037 | 89.33 +0.05 −0.05 | 0.738 +0.026 −0.028 | 63.56 +2.65 −2.15 | 4.803 +0.086 −0.072 | 570 +19 −18 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 3.9 yr; T0 2455718.065645 ± 0.001170, P 56.43504810 ± 1.5e-4 d; χ²ᵣ 0.7224, scatter 6.25 min (median error 9.25 min). No flag.

No period stands out in the O − C.

Period change (not significant): 33.05 ± 24000 ms/yr (ΔBIC 3.219).

![O − C of Kepler-986 b](figures/Kepler-986_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 23560 m/s, mass < 585.1 M Jup (95%), e held.

![Kepler-986 b folded, Kepler](figures/Kepler-986_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-986 b subtracted; 91,013 points over 1875.84 d, white noise 5990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.5571 d | 9411 | 1.35 | 6.914 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 71.04562 d | 5048 | 2.68 | 6.628 | 3 | candidate |
| 52.7105 d | 5119 | 1.47 | 6.626 | 5 | unstable |
| 67.4161 d | 4070 | 2.08 | 6.5 | 5 | candidate |
| 50.74877 d | 4877 | 2.47 | 6.074 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-986 b subtracted; 64,560 points over 1459.45 d, white noise 146.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.04367 d | 79.5 | 1.54 | 6.274 | 55 | candidate |
| 9.357785 d | 56.9 | 1.12 | 5.949 | 42 | candidate |
| 2.337595 d | 33.61 | 0.707 | 5.705 | 0 |  (0 transits with data) |
| 7.474104 d | 53.25 | 0.882 | 5.675 | 0 |  (0 transits with data) |
| 2.746846 d | 33.58 | 0.81 | 5.641 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

