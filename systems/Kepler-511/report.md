# Kepler-511

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010386922 | 19 | 29 min, 59 s | 221,929 | 2454954 to 2456424 |

## Kepler-511 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 4 | 1.75 | 0.05042 +0.00032 −0.00031 | 89.72 +0.02 −0.02 | 0.586 +0.024 −0.030 | 119.09 +2.90 −2.65 | 16.592 +0.061 −0.058 | 2542 +32 −31 | ok, 4 windows |

**All missions on one line:** 4 times over 3.2 yr; T0 2455829.947671 ± 0.000558, P 296.63755291 ± 3.9e-4 d; χ²ᵣ 0.0562, scatter 0.2913 min (median error 1.75 min). No flag.

![O − C of Kepler-511 b](figures/Kepler-511_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-511 b folded, Kepler](figures/Kepler-511_b_kepler_fold.svg)

## Kepler-511 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 42 | 41 | 7.3 | 0.02101 +0.00022 −0.00023 | 88.54 +0.19 −0.18 | 0.560 +0.045 −0.054 | 22.06 +0.83 −0.84 | 7.880 +0.042 −0.045 | 441 +9 −10 | ok, 41 windows |

**All missions on one line:** 41 times over 3.9 yr; T0 2455690.731601 ± 0.000731, P 26.62942152 ± 4.7e-5 d; χ²ᵣ 0.7768, scatter 6.638 min (median error 7.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -733.4 ± 7290 ms/yr (ΔBIC 3.703).

![O − C of Kepler-511 c](figures/Kepler-511_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-511 c folded, Kepler](figures/Kepler-511_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-511 b, Kepler-511 c subtracted; 221,334 points over 1470.42 d, white noise 98.91 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.43938 d | 101.9 | 2.4 | 6.845 | 14 | candidate |
| 5.233501 d | 26.92 | 1.75 | 6.389 | 222 | candidate |
| 0.5899955 d | 14.76 | 0.622 | 6.355 | 197 | alias |
| 6.450606 d | 38.49 | 0.935 | 6.2 | 17 | candidate |
| 20.23643 d | 41.55 | 2.79 | 6.147 | 56 | alias (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

