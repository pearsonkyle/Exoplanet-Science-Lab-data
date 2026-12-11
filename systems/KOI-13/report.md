# KOI-13

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158324245 | 12 | 2 min | 201,829 | 2458683 to 2460559 |
| Kepler | kplr009941662 | 41 | 29 min, 59 s | 1,528,978 | 2454954 to 2456424 |

## KOI-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 163 | 163 | 1.01 | 0.08418 +0.00026 −0.00030 | 85.19 +0.67 −0.55 | 0.358 +0.035 −0.046 | 4.26 +0.07 −0.06 | 3.277 +0.010 −0.010 | 7086 +44 −51 | ok, not converged, 82 windows |
| Kepler | 700 | 696 | 0.125 | 0.06461 +0.00000 −0.00000 | 82.48 +0.00 −0.00 | 0.523 +0.000 −0.000 | 3.99 +0.00 −0.00 | 3.185 +0.000 −0.000 | 4174 +0 −0 | ok, not converged, 232 windows |

TESS fit: 82 of 163 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

Kepler fit: Short cadence binned to 300 s in 589 windows (the model integrates over the longer exposure).

Kepler fit: 232 of 696 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 859 times over 15.3 yr; T0 2455807.142421 ± 0.000004, P 1.76358762 ± 1.4e-8 d; χ²ᵣ 1.139, scatter 0.5304 min (median error 0.132 min). No flag.

No period stands out in the O − C.

Period change (not significant): -0.2042 ± 0.446 ms/yr (ΔBIC 6.518).

![O − C of KOI-13 b](figures/KOI-13_b_oc.svg)

![KOI-13 b folded, TESS](figures/KOI-13_b_tess_fold.svg)

![KOI-13 b folded, Kepler](figures/KOI-13_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-13 b subtracted; 201,004 points over 1875.85 d, white noise 1570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8817905 d | 178.7 | 3.46 | 13.67 | 326 | residue (one transit deviates (epoch 384, -5.3σ; another planet's transit or a gap's edge?)) |
| 1.763589 d | 224.9 | 3.21 | 11.87 | 163 | residue (secondary eclipse at phase 0.494, 62% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 3.52719 d | 236.8 | 3.16 | 8.732 | 80 | residue |
| 2.645379 d | 187.6 | 3.67 | 8.384 | 106 | residue (secondary eclipse at phase 0.665, 85% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 5.290743 d | 268.9 | 3.33 | 8.266 | 53 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-13 b subtracted; 1,522,861 points over 1470.43 d, white noise 109.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.763598 d | 97.09 | 3.15 | 54.53 | 700 | residue (secondary eclipse at phase 0.409, 51% of the transit's depth (SNR 27.9): a companion that bright is a star (eclipsing binary)) |
| 0.8817782 d | 54.79 | 3.28 | 43.61 | 1399 | residue (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 31.3σ; odd/even depths differ by 27.0σ (94 and 26 ppm): an eclipsing binary at 1.7636 d?) |
| 3.527202 d | 95.84 | 3.32 | 38.26 | 352 | residue (secondary eclipse at phase 0.503, 97% of the transit's depth (SNR 37.0): a companion that bright is a star (eclipsing binary)) |
| 0.5878618 d | 35.82 | 3.2 | 34.87 | 2103 | residue |
| 5.290755 d | 99.52 | 3.22 | 32.19 | 231 | residue (secondary eclipse at phase 0.334, 94% of the transit's depth (SNR 30.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

