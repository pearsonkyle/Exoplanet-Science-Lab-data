# Kepler-1517

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158555987 | 10 | 2 min | 175,503 | 2458683 to 2460533 |
| Kepler | kplr007515679 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1517 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 13.4) | — | 0.05047 +0.00352 −0.00318 | 83.06 +0.41 −0.44 | 0.920 +0.014 −0.015 | 7.61 +0.38 −0.39 | 2.848 +0.126 −0.139 | 2547 +368 −311 | ok, 45 windows |
| Kepler | 240 | 216 | 4.52 | 0.05166 +0.00067 −0.00086 | 83.20 +0.21 −0.22 | 0.920 +0.006 −0.007 | 7.77 +0.19 −0.19 | 2.801 +0.022 −0.023 | 2668 +69 −88 | ok, not converged, 216 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459608.57431 ± 0.00162, P 5.5460985 ± 0.0000168 d, 2230 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 216 times over 4.0 yr; T0 2455687.495054 ± 0.000237, P 5.54608035 ± 3.2e-6 d; χ²ᵣ 2.119, scatter 8.895 min (median error 4.52 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -391.3 ± 524 ms/yr (ΔBIC 4.195).

![O − C of Kepler-1517 b](figures/Kepler-1517_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 228 times over 15.26 yr (Kepler 216, TESS 12): dP/dt 27.96 ± 63.9 ms/yr (ΔBIC 5.238). No flag.

![All published times of Kepler-1517 b](figures/Kepler-1517_b_baseline.svg)

![Kepler-1517 b folded, TESS](figures/Kepler-1517_b_tess_fold.svg)

![Kepler-1517 b folded, Kepler](figures/Kepler-1517_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1517 b subtracted; 174,745 points over 1849.78 d, white noise 3077 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6542681 d | 524.9 | 5.96 | 12.58 | 387 | threshold |
| 1.268259 d | 526 | 11.9 | 12.37 | 205 | candidate |
| 1.308499 d | 549.9 | 5.89 | 9.311 | 194 | alias (secondary eclipse at phase 0.469, 87% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 2.536532 d | 567.8 | 11.5 | 9.277 | 103 | alias (secondary eclipse at phase 0.472, 85% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 3.804918 d | 588.3 | 13.2 | 8.572 | 70 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1517 b subtracted; 65,087 points over 1470.42 d, white noise 148.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6542636 d | 590.9 | 6.47 | 35.31 | 2077 | threshold |
| 1.308513 d | 598.3 | 6.4 | 25.17 | 1036 | alias (secondary eclipse at phase 0.509, 99% of the transit's depth (SNR 25.0): a companion that bright is a star (eclipsing binary)) |
| 1.26837 d | 372.7 | 12.9 | 22.27 | 1084 | threshold |
| 1.962779 d | 603.5 | 6.41 | 20.72 | 689 | alias (secondary eclipse at phase 0.658, 98% of the transit's depth (SNR 20.3): a companion that bright is a star (eclipsing binary)) |
| 2.617052 d | 620.3 | 6.11 | 17.97 | 511 | alias (secondary eclipse at phase 0.502, 97% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

