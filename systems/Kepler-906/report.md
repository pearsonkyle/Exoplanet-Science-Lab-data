# Kepler-906

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137154728 | 4 | 2 min | 72,232 | 2460313 to 2460559 |
| Kepler | kplr005009743 | 17 | 29 min, 59 s | 105,799 | 2454965 to 2456424 |

## Kepler-906 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 27 | 14.9 | 0.01985 +0.00041 −0.00039 | 89.54 +0.14 −0.12 | 0.417 +0.086 −0.109 | 51.26 +2.45 −2.04 | 5.768 +0.100 −0.093 | 394 +17 −15 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 27 times over 3.7 yr; T0 2455711.439408 ± 0.001840, P 41.69779929 ± 1.8e-4 d; χ²ᵣ 0.8006, scatter 14.01 min (median error 14.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4744 ± 37400 ms/yr (ΔBIC 3.28).

![O − C of Kepler-906 b](figures/Kepler-906_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-906 b folded, Kepler](figures/Kepler-906_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-906 b subtracted; 71,849 points over 246.344 d, white noise 10530 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 3.85. Listed: 0.9690276 d (2144 ppm, SNR 13.68, 107 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9690276 d | 2144 | 2.86 | 13.68 | 107 | threshold |
| 1.937914 d | 2665 | 2.27 | 11.03 | 54 | alias (secondary eclipse at phase 0.496, 79% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 1.453715 d | 1763 | 2.99 | 9.316 | 69 | threshold (odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (2424 and 1149 ppm): an eclipsing binary at 2.9074 d?; secondary eclipse at phase 0.329, 79% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 2.907341 d | 2411 | 3.06 | 9.149 | 35 | alias (secondary eclipse at phase 0.329, 79% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 3.87561 d | 2579 | 2.89 | 8.327 | 27 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-906 b subtracted; 105,449 points over 1459.45 d, white noise 170 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.87724 d | 65.02 | 1.19 | 5.706 | 53 | alias |
| 32.48475 d | 76.49 | 2.28 | 5.485 | 40 | candidate (one transit deviates (epoch 25, 3.7σ; another planet's transit or a gap's edge?)) |
| 17.81803 d | 77.69 | 1.4 | 5.445 | 39 | candidate |
| 5.903705 d | 65.48 | 0.536 | 5.316 | 5 | candidate |
| 1.862227 d | 31.58 | 0.719 | 5.233 | 16 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

