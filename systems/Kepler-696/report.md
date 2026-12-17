# Kepler-696

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138219428 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr005881688 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-696 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 5.42) | — | — | — | — | — | — | — | not run |
| Kepler | 319 | 317 | 4.12 | 0.05139 +0.00069 −0.00076 | 86.45 +0.54 −0.49 | 0.595 +0.050 −0.064 | 9.61 +0.49 −0.46 | 2.899 +0.025 −0.023 | 2641 +72 −77 | ok, not converged, 317 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.42; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 317 times over 4.0 yr; T0 2455683.290166 ± 0.000169, P 4.19042509 ± 1.7e-6 d; χ²ᵣ 1.111, scatter 4.701 min (median error 4.12 min). Flags: period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 1090 ± 289 ms/yr (ΔBIC -10.08).

![O − C of Kepler-696 b](figures/Kepler-696_b_oc.svg)

**Velocities:** no velocities.

![Kepler-696 b folded, Kepler](figures/Kepler-696_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-696 b subtracted; 36,398 points over 52.6537 d, white noise 45910 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6009251 d | 17340 | 1.87 | 12.35 | 86 | threshold (secondary eclipse at phase 0.755, 94% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 0.7510794 d | 17820 | 1.8 | 11.09 | 68 | threshold (secondary eclipse at phase 0.615, 88% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 0.9013744 d | 17190 | 1.88 | 10.19 | 59 | threshold (secondary eclipse at phase 0.333, 98% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 1.051739 d | 18190 | 1.81 | 9.695 | 51 | threshold (secondary eclipse at phase 0.850, 88% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 1.201813 d | 18530 | 1.75 | 8.953 | 43 | alias (secondary eclipse at phase 0.253, 92% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-696 b subtracted; 64,572 points over 1459.45 d, white noise 413.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.689157 d | 118 | 0.311 | 5.637 | 0 |  (0 transits with data) |
| 0.587866 d | 70.4 | 0.301 | 5.62 | 0 |  (0 transits with data) |
| 2.909187 d | 71.37 | 1.18 | 5.107 | 177 | alias |
| 1.0258 d | 66.48 | 0.452 | 4.911 | 0 |  (0 transits with data) |
| 2.469441 d | 80.92 | 0.681 | 4.755 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

