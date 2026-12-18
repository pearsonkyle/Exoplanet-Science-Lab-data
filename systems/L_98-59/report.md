# L 98-59

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 307210830 | 27 | 2 min | 452,169 | 2458354 to 2461046 |

## L 98-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 290 | folded (SNR 59.5) | — | 0.02528 +0.00025 −0.00026 | 87.60 +0.28 −0.24 | 0.605 +0.038 −0.047 | 14.44 +0.58 −0.55 | 0.988 +0.008 −0.007 | 639 +13 −13 | ok, not converged, 288 windows |

TESS: too shallow to time transit by transit; all 335 transits folded at one period: T0 2459700.01432 ± 0.000877, P 2.2531142 ± 0.00000254 d, 623 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 11.310 +1.460 −1.090 g/cm³, every a/R★ from it): Rp/R★ 0.02494 +0.00060 −0.00069, i 87.80 +0.37 −0.27°, b 0.556 +0.049 −0.076, a/R★ 14.48 +0.60 −0.48.

**Velocities:** no posterior.

![L 98-59 b folded, TESS](figures/L_98-59_b_tess_fold.svg)

## L 98-59 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 174 | 164 | 1.61 | — | — | — | — | — | — | no posterior, 164 windows |

TESS fit: The sampler stopped (time limit reached) with 4.2 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 164 times over 7.4 yr; T0 2459618.412154 ± 0.000119, P 3.69067527 ± 5.2e-7 d; χ²ᵣ 1.942, scatter 2.354 min (median error 1.61 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 395.67 d, half-amplitude 2.438 ± 0.181 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 9.63e-23 (near the sampling: an alias is possible).

![O − C of L 98-59 c](figures/L_98-59_c_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## L 98-59 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 89 | 79 | 1.84 | 0.04566 +0.00145 −0.00129 | 88.34 +0.08 −0.06 | 0.938 +0.006 −0.007 | 32.49 +1.27 −0.94 | 0.810 +0.015 −0.010 | 2085 +135 −116 | ok, not converged, 79 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 79 times over 7.3 yr; T0 2459532.504424 ± 0.000177, P 7.45072945 ± 1.5e-6 d; χ²ᵣ 1.469, scatter 2.419 min (median error 1.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): -134.5 ± 141 ms/yr (ΔBIC 3.035).

![O − C of L 98-59 d](figures/L_98-59_d_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 11.310 +1.460 −1.090 g/cm³, every a/R★ from it): Rp/R★ 0.04662 +0.00153 −0.00165, i 88.33 +0.08 −0.07°, b 0.938 +0.006 −0.008, a/R★ 32.14 +1.32 −1.07.

**Velocities:** no posterior.

![L 98-59 d folded, TESS](figures/L_98-59_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** L 98-59 b, L 98-59 c, L 98-59 d subtracted; 450,278 points over 2691.72 d, white noise 768.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Listed: 1.049184 d (194.5 ppm, SNR 33.57, 606 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.049184 d | 194.5 | 1.46 | 33.57 | 606 | threshold (inconsistent depths: χ²/dof 1.3; odd/even transits offset by 5.8 min (3.6σ): an eccentric eclipsing binary at 2.0984 d?) |
| 0.5245915 d | 123.7 | 1.27 | 28.04 | 1211 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 19.4σ; odd/even depths differ by 19.3σ (209 and 39 ppm): an eclipsing binary at 1.0492 d?) |
| 2.098364 d | 199 | 1.47 | 24.51 | 306 | alias (secondary eclipse at phase 0.502, 95% of the transit's depth (SNR 23.1): a companion that bright is a star (eclipsing binary)) |
| 3.14756 d | 204.1 | 1.49 | 20.37 | 198 | alias (secondary eclipse at phase 0.668, 93% of the transit's depth (SNR 19.1): a companion that bright is a star (eclipsing binary)) |
| 4.196728 d | 206.8 | 1.39 | 17.54 | 154 | alias (secondary eclipse at phase 0.500, 99% of the transit's depth (SNR 17.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

