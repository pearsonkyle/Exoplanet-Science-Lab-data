# Kepler-1447

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416281317 | 8 | 2 min | 130,150 | 2459420 to 2460559 |
| Kepler | kplr012156174 | 9 | 29 min | 30,546 | 2454965 to 2456424 |

## Kepler-1447 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 11 | 14.7 | 0.02857 +0.00082 −0.00082 | 89.45 +0.07 −0.07 | 0.618 +0.050 −0.058 | 63.87 +2.96 −2.93 | 5.568 +0.168 −0.150 | 816 +48 −46 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.9 yr; T0 2455730.219294 ± 0.002950, P 56.67493923 ± 4.5e-4 d; χ²ᵣ 0.3318, scatter 9.205 min (median error 14.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4136 ± 67000 ms/yr (ΔBIC 2.394).

![O − C of Kepler-1447 b](figures/Kepler-1447_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1447 b folded, Kepler](figures/Kepler-1447_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1447 b subtracted; 129,532 points over 1139.21 d, white noise 16960 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.81754 d | 16830 | 1.04 | 6.485 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 52.67234 d | 11040 | 1.17 | 5.997 | 3 | unstable (single event: one transit carries 70% of the SNR²) |
| 12.47021 d | 6524 | 0.791 | 5.723 | 12 | candidate |
| 48.34311 d | 8096 | 1.62 | 5.408 | 3 | candidate |
| 9.784437 d | 3921 | 1.15 | 5.37 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1447 b subtracted; 30,455 points over 1459.45 d, white noise 369.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.950616 d | 122.6 | 0.737 | 5.49 | 0 |  (0 transits with data) |
| 25.5936 d | 334.8 | 0.887 | 5.473 | 0 |  (0 transits with data) |
| 0.5605544 d | 112.1 | 0.151 | 5.217 | 0 |  (0 transits with data) |
| 15.69531 d | 204.5 | 1.29 | 5.149 | 24 | candidate |
| 8.341483 d | 179.8 | 0.888 | 5.101 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

