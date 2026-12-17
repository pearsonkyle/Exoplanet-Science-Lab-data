# Kepler-731

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272366748 | 6 | 2 min | 109,797 | 2459420 to 2460559 |
| Kepler | kplr009166862 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-731 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | folded (SNR 21.2) | — | 0.12440 +0.00434 −0.00418 | 87.74 +1.55 −1.63 | 0.370 +0.203 −0.244 | 9.35 +0.60 −0.96 | 3.361 +0.115 −0.106 | 15476 +1099 −1022 | ok, 41 windows |
| Kepler | 349 | 349 | 0.841 | 0.11848 +0.00089 −0.00149 | 88.17 +0.82 −0.35 | 0.312 +0.054 −0.135 | 9.79 +0.30 −0.17 | 3.238 +0.009 −0.013 | 14037 +211 −350 | ok, not converged, 349 windows |

TESS: too shallow to time transit by transit; all 44 transits folded at one period: T0 2459988.97631 ± 0.00265, P 3.8556106 ± 0.000031 d, 14800 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 349 times over 4.0 yr; T0 2455689.976346 ± 0.000033, P 3.85560369 ± 3.0e-7 d; χ²ᵣ 1.109, scatter 1.15 min (median error 0.841 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3.127 ± 50.6 ms/yr (ΔBIC 5.851).

![O − C of Kepler-731 b](figures/Kepler-731_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 352 times over 15.18 yr (Kepler 349, TESS 3): dP/dt 32.56 ± 41.3 ms/yr (ΔBIC 5.242). No flag.

![All published times of Kepler-731 b](figures/Kepler-731_b_baseline.svg)

![Kepler-731 b folded, TESS](figures/Kepler-731_b_tess_fold.svg)

![Kepler-731 b folded, Kepler](figures/Kepler-731_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-731 b subtracted; 109,368 points over 1139.21 d, white noise 33150 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.7157 d | 20600 | 3.06 | 7.271 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 50.45697 d | 15500 | 3.06 | 6.961 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 84.09144 d | 18170 | 3.32 | 6.674 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 78.29885 d | 13860 | 3.32 | 6.343 | 3 | alias (single event: one transit carries 55% of the SNR²) |
| 35.47639 d | 16170 | 1.69 | 5.83 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-731 b subtracted; 64,660 points over 1459.45 d, white noise 440.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.855368 d | 160.6 | 2.35 | 13.41 | 349 | residue (inconsistent depths: χ²/dof 8.6) |
| 7.711434 d | 151.9 | 2.96 | 10.24 | 181 | residue (inconsistent depths: χ²/dof 10.0; secondary eclipse at phase 0.499, 87% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 93.50046 d | 548 | 2.88 | 9.86 | 15 | residue (inconsistent depths: χ²/dof 14.7; odd/even depths differ by 8.3σ; odd/even depths differ by 8.0σ (73 and 967 ppm): an eclipsing binary at 187.0009 d?; secondary eclipse at phase 0.041, 72% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 11.56612 d | 203.6 | 2.35 | 9.725 | 117 | residue (inconsistent depths: χ²/dof 8.1) |
| 34.69988 d | 284.2 | 3.38 | 9.633 | 40 | residue (inconsistent depths: χ²/dof 10.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

