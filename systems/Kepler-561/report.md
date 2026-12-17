# Kepler-561

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270700432 | 4 | 2 min | 72,330 | 2460313 to 2460559 |
| Kepler | kplr008890783 | 34 | 29 min, 59 s | 1,182,860 | 2454965 to 2456424 |

## Kepler-561 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 18 | 1.48 | 0.06787 +0.00050 −0.00057 | 89.65 +0.06 −0.05 | 0.419 +0.050 −0.063 | 68.95 +1.91 −1.80 | 6.353 +0.028 −0.031 | 4606 +68 −76 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 18 times over 3.8 yr; T0 2455729.899889 ± 0.000614, P 58.36198897 ± 8.0e-5 d; χ²ᵣ 6.865, scatter 3.656 min (median error 1.48 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -469.4 ± 13200 ms/yr (ΔBIC 2.882).

![O − C of Kepler-561 b](figures/Kepler-561_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-561 b folded, Kepler](figures/Kepler-561_b_kepler_fold.svg)

## Kepler-561 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 67.5) | — | 0.02607 +0.00042 −0.00043 | 87.46 +0.26 −0.27 | 0.629 +0.039 −0.042 | 14.21 +0.59 −0.57 | 2.336 +0.023 −0.024 | 680 +22 −22 | ok, not converged, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 239 transits folded at one period: T0 2455692.18112 ± 0.00199, P 5.3501581 ± 0.0000253 d, 648 ppm in the fold.

Kepler fit: 96 of 191 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-561 c folded, Kepler](figures/Kepler-561_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-561 b, Kepler-561 c subtracted; 71,956 points over 246.344 d, white noise 13060 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.433232 d | 3571 | 1.37 | 6.148 | 15 | candidate |
| 1.923452 d | 2666 | 0.601 | 5.529 | 51 | candidate |
| 2.872302 d | 2476 | 1.05 | 5.498 | 34 | candidate |
| 4.760708 d | 3716 | 0.728 | 5.464 | 21 | candidate |
| 1.193297 d | 1383 | 1.23 | 5.297 | 84 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-561 b, Kepler-561 c subtracted; 1,179,549 points over 1459.46 d, white noise 1048 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.77553 d | 248.7 | 2.54 | 7.278 | 15 | threshold (one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 87.92304 d | 155.8 | 5.13 | 6.311 | 12 | alias |
| 4.589258 d | 57.56 | 1.92 | 6.111 | 257 | alias |
| 2.963814 d | 63.88 | 0.979 | 6.049 | 265 | candidate |
| 1.16459 d | 24.15 | 2.37 | 5.659 | 1017 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

