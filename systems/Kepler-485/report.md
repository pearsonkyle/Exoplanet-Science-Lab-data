# Kepler-485

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27318774 | 10 | 2 min | 174,099 | 2459420 to 2460584 |
| Kepler | kplr012019440 | 23 | 29 min, 59 s | 593,667 | 2454965 to 2456424 |

## Kepler-485 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | folded (SNR 42.9) | — | 0.12327 +0.00226 −0.00226 | 88.64 +0.99 −1.05 | 0.209 +0.148 −0.152 | 8.81 +0.21 −0.34 | 3.105 +0.044 −0.044 | 15196 +562 −552 | ok, 73 windows |
| Kepler | 346 | 346 | 0.587 | 0.11759 +0.00026 −0.00030 | 88.54 +0.22 −0.15 | 0.226 +0.023 −0.033 | 8.91 +0.05 −0.05 | 3.052 +0.003 −0.003 | 13826 +61 −72 | ok, not converged, 346 windows |

TESS: too shallow to time transit by transit; all 87 transits folded at one period: T0 2460003.45141 ± 0.00248, P 3.2432654 ± 0.0000239 d, 15000 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 119 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 346 times over 4.0 yr; T0 2455673.699686 ± 0.000022, P 3.24325979 ± 1.8e-7 d; χ²ᵣ 1.073, scatter 0.6323 min (median error 0.587 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6.19 ± 31.6 ms/yr (ΔBIC 5.805).

![O − C of Kepler-485 b](figures/Kepler-485_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 388 times over 15.38 yr (Kepler 346, TESS 42): dP/dt -1.969 ± 8.43 ms/yr (ΔBIC 5.906). No flag.

![All published times of Kepler-485 b](figures/Kepler-485_b_baseline.svg)

![Kepler-485 b folded, TESS](figures/Kepler-485_b_tess_fold.svg)

![Kepler-485 b folded, Kepler](figures/Kepler-485_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-485 b subtracted; 173,251 points over 1164.34 d, white noise 20990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.06025 d | 9781 | 3.03 | 7.1 | 4 | candidate |
| 87.59539 d | 9853 | 2.12 | 5.855 | 4 | candidate |
| 5.833652 d | 7811 | 0.231 | 5.461 | 42 | alias |
| 1.576882 d | 2170 | 0.753 | 5.232 | 154 | alias |
| 21.94599 d | 6623 | 1.06 | 4.816 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-485 b subtracted; 592,196 points over 1459.45 d, white noise 390.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Listed: 0.6486515 d (203.7 ppm, SNR 14.13, 585 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.243257 d | 876.3 | 0.275 | 29.39 | 118 | residue |
| 1.62163 d | 523.9 | 0.212 | 21.98 | 235 | residue (odd/even depths differ by 19.5σ (986 and 53 ppm): an eclipsing binary at 3.2433 d?) |
| 6.486511 d | 894.6 | 0.259 | 20.55 | 58 | residue |
| 9.729785 d | 949.3 | 0.273 | 18.94 | 41 | residue |
| 1.081085 d | 332.2 | 0.225 | 17.72 | 351 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

