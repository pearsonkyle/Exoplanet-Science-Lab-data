# Kepler-533

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26962715 | 11 | 30 min, 10 min, 3 min, 2 min | 96,117 | 2458683 to 2460559 |
| Kepler | kplr011194032 | 18 | 29 min, 59 s | 221,462 | 2454965 to 2456424 |

## Kepler-533 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 41 | 2.97 | 0.03777 +0.00051 −0.00043 | 89.77 +0.15 −0.14 | 0.204 +0.112 −0.132 | 50.12 +0.97 −1.47 | 4.417 +0.040 −0.039 | 1427 +39 −32 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 41 times over 3.8 yr; T0 2455704.631864 ± 0.000371, P 28.51120000 ± 2.5e-5 d; χ²ᵣ 1.3, scatter 3.586 min (median error 2.97 min). No flag.

No period stands out in the O − C.

Period change (not significant): -877.8 ± 4160 ms/yr (ΔBIC 3.656).

![O − C of Kepler-533 b](figures/Kepler-533_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-533 b folded, Kepler](figures/Kepler-533_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-533 b subtracted; 95,588 points over 1875.84 d, white noise 6675 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.70511 d | 81180 | 0.247 | 20.94 | 0 | alias (0 transits with data) |
| 94.66331 d | 79800 | 0.272 | 20.74 | 0 | alias (0 transits with data) |
| 47.72395 d | 79170 | 0.272 | 20.51 | 0 | alias (0 transits with data) |
| 81.62788 d | 76650 | 0.272 | 20.19 | 0 | alias (0 transits with data) |
| 54.017 d | 77680 | 0.247 | 20.06 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-533 b subtracted; 220,845 points over 1459.45 d, white noise 171.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.17423 d | 115.2 | 0.916 | 6.868 | 6 | candidate |
| 86.35618 d | 113.4 | 4.55 | 6.753 | 14 | alias |
| 7.41023 d | 61.18 | 1.3 | 6.587 | 111 | candidate (inconsistent depths: χ²/dof 1.6) |
| 11.14826 d | 89.7 | 0.863 | 6.404 | 9 | alias (one transit deviates (epoch 43, 5.5σ; another planet's transit or a gap's edge?)) |
| 19.39391 d | 64.54 | 2.76 | 6.392 | 63 | alias (one transit deviates (epoch 32, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

