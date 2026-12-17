# Kepler-711

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273234664 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007303253 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-711 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | 47 | 13.7 | 0.03047 +0.00066 −0.00065 | 89.73 +0.19 −0.20 | 0.196 +0.132 −0.136 | 41.60 +1.19 −1.40 | 4.363 +0.083 −0.093 | 929 +41 −39 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455690.904739 ± 0.001450, P 23.58917402 ± 7.6e-5 d; χ²ᵣ 1.18, scatter 14.77 min (median error 13.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16030 ± 13200 ms/yr (ΔBIC 2.101).

![O − C of Kepler-711 b](figures/Kepler-711_b_oc.svg)

**Velocities:** no velocities.

![Kepler-711 b folded, Kepler](figures/Kepler-711_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-711 b subtracted; 36,394 points over 52.654 d, white noise 36630 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.434465 d | 26890 | 0.548 | 5.979 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.24113 d | 11710 | 0.353 | 5.909 | 40 | candidate |
| 17.26329 d | 38320 | 0.421 | 5.732 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 1.353545 d | 7970 | 0.672 | 5.35 | 37 | candidate |
| 3.296303 d | 7572 | 1.8 | 5.343 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-711 b subtracted; 64,582 points over 1459.45 d, white noise 409 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.756027 d | 162.1 | 0.895 | 5.614 | 0 |  (0 transits with data) |
| 1.375374 d | 92.99 | 0.369 | 5.427 | 0 |  (0 transits with data) |
| 0.9093961 d | 95.83 | 0.223 | 5.36 | 0 |  (0 transits with data) |
| 10.15729 d | 125.5 | 1.43 | 5.292 | 114 | candidate |
| 5.078652 d | 91.77 | 1.32 | 5.273 | 180 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

