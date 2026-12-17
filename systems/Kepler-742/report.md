# Kepler-742

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164558468 | 3 | 2 min | 46,842 | 2460480 to 2460559 |
| Kepler | kplr009875711 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-742 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | 156 | 5.63 | 0.04145 +0.00056 −0.00062 | 88.96 +0.25 −0.21 | 0.418 +0.067 −0.092 | 23.00 +0.90 −0.79 | 2.651 +0.031 −0.026 | 1718 +47 −51 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 156 times over 4.0 yr; T0 2455694.236086 ± 0.000329, P 8.36087040 ± 6.4e-6 d; χ²ᵣ 1.139, scatter 7.231 min (median error 5.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): 850 ± 1060 ms/yr (ΔBIC 4.318).

![O − C of Kepler-742 b](figures/Kepler-742_b_oc.svg)

**Velocities:** no velocities.

![Kepler-742 b folded, Kepler](figures/Kepler-742_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-742 b subtracted; 46,574 points over 79.3176 d, white noise 18430 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.20016 d | 11380 | 0.655 | 5.753 | 6 | candidate |
| 25.589 d | 10260 | 2.06 | 5.357 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.839568 d | 5077 | 0.471 | 5.292 | 36 | candidate |
| 3.420911 d | 7700 | 0.378 | 5.255 | 19 | candidate |
| 0.8844083 d | 3005 | 0.628 | 5.177 | 74 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-742 b subtracted; 64,559 points over 1459.45 d, white noise 381.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.53827 d | 235.3 | 1.58 | 5.979 | 38 | candidate |
| 71.49593 d | 196.8 | 4.25 | 5.795 | 19 | candidate |
| 5.974227 d | 130.9 | 0.822 | 5.782 | 0 |  (0 transits with data) |
| 2.987114 d | 89.41 | 0.8 | 5.526 | 0 |  (0 transits with data) |
| 0.9605574 d | 105.8 | 0.179 | 5.498 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

