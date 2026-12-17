# Kepler-553

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010937029 | 19 | 29 min, 59 s | 469,404 | 2454965 to 2456424 |

## Kepler-553 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 241 | 240 | 3.77 | 0.04797 +0.00040 −0.00035 | 89.18 +0.55 −0.57 | 0.163 +0.107 −0.108 | 11.45 +0.13 −0.27 | 2.788 +0.014 −0.014 | 2301 +39 −34 | ok, 240 windows |

Kepler fit: Short cadence binned to 300 s in 72 windows (the model integrates over the longer exposure).

**All missions on one line:** 240 times over 4.0 yr; T0 2455685.241172 ± 0.000153, P 4.03046728 ± 1.6e-6 d; χ²ᵣ 0.8039, scatter 3.644 min (median error 3.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): -31.51 ± 246 ms/yr (ΔBIC 5.464).

![O − C of Kepler-553 b](figures/Kepler-553_b_oc.svg)

**Velocities:** no velocities.

![Kepler-553 b folded, Kepler](figures/Kepler-553_b_kepler_fold.svg)

## Kepler-553 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 1.56 | 0.11818 +0.00058 −0.00062 | 89.83 +0.00 −0.00 | 0.763 +0.010 −0.010 | 212.48 +2.55 −2.68 | 12.203 +0.057 −0.063 | 13966 +137 −146 | ok, 5 windows |

**All missions on one line:** 5 times over 3.6 yr; T0 2455688.683606 ± 0.000498, P 328.23983451 ± 3.5e-4 d; χ²ᵣ 0.3842, scatter 0.7504 min (median error 1.56 min). No flag.

![O − C of Kepler-553 c](figures/Kepler-553_c_oc.svg)

**Velocities:** no velocities.

![Kepler-553 c folded, Kepler](figures/Kepler-553_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-553 b, Kepler-553 c subtracted; 468,217 points over 1459.45 d, white noise 402.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.06039 d | 66.8 | 7.3 | 6.685 | 127 | residue (inconsistent depths: χ²/dof 2.1) |
| 12.89254 d | 113.8 | 2.76 | 5.625 | 81 | alias |
| 82.89754 d | 301.4 | 2.17 | 5.382 | 13 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 3, 5.0σ; another planet's transit or a gap's edge?)) |
| 1.70513 d | 60.94 | 1.11 | 5.157 | 279 | alias |
| 95.58132 d | 253.3 | 3.33 | 5.076 | 11 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

