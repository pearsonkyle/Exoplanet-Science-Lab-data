# Kepler-502

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159578156 | 2 | 2 min | 35,349 | 2460507 to 2460559 |
| Kepler | kplr008026752 | 18 | 29 min, 59 s | 227,618 | 2454965 to 2456424 |

## Kepler-502 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | 276 | 8.27 | 0.03296 +0.00032 −0.00027 | 88.78 +0.83 −1.20 | 0.166 +0.149 −0.112 | 7.74 +0.10 −0.27 | 4.322 +0.026 −0.022 | 1086 +21 −18 | ok, not converged, 276 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 276 times over 4.0 yr; T0 2455687.521464 ± 0.000348, P 4.28687164 ± 3.6e-6 d; χ²ᵣ 1.148, scatter 9.52 min (median error 8.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): -645.5 ± 584 ms/yr (ΔBIC 4.217).

![O − C of Kepler-502 b](figures/Kepler-502_b_oc.svg)

**Velocities:** no velocities.

![Kepler-502 b folded, Kepler](figures/Kepler-502_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-502 b subtracted; 35,168 points over 52.6509 d, white noise 20820 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.562805 d | 12830 | 0.59 | 5.722 | 7 | candidate |
| 7.034745 d | 7362 | 1.2 | 5.083 | 8 | candidate |
| 3.182749 d | 6033 | 0.848 | 4.788 | 16 | candidate |
| 3.518266 d | 7636 | 0.563 | 4.772 | 14 | alias |
| 2.95257 d | 7260 | 0.531 | 4.731 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-502 b subtracted; 227,070 points over 1459.45 d, white noise 346.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.273836 d | 109.1 | 0.719 | 5.892 | 27 | residue |
| 3.255979 d | 107.7 | 0.558 | 5.871 | 36 | candidate |
| 3.140803 d | 91.56 | 0.714 | 5.757 | 38 | alias |
| 1.408464 d | 57.72 | 0.795 | 5.697 | 84 | alias |
| 0.5832483 d | 50.59 | 0.416 | 5.612 | 201 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

