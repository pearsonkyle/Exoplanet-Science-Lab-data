# Kepler-610

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008822216 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-610 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 191 | 184 | 6.31 | 0.03363 +0.00052 −0.00054 | 88.78 +0.54 −0.35 | 0.395 +0.089 −0.165 | 18.47 +1.04 −0.87 | 2.768 +0.033 −0.028 | 1131 +35 −36 | ok, 184 windows |

**All missions on one line:** 184 times over 4.0 yr; T0 2455708.606712 ± 0.000319, P 6.99692437 ± 5.6e-6 d; χ²ᵣ 1.052, scatter 6.517 min (median error 6.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): 693.1 ± 944 ms/yr (ΔBIC 4.648).

![O − C of Kepler-610 b](figures/Kepler-610_b_oc.svg)

**Velocities:** no velocities.

![Kepler-610 b folded, Kepler](figures/Kepler-610_b_kepler_fold.svg)

## Kepler-610 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 7 | 21.6 | 0.02482 +0.00069 −0.00070 | 89.94 +0.04 −0.05 | 0.141 +0.117 −0.097 | 135.50 +3.47 −3.86 | 8.651 +0.193 −0.193 | 616 +35 −34 | ok, 7 windows |

**All missions on one line:** 7 times over 3.7 yr; T0 2455735.633390 ± 0.011800, P 151.86123090 ± 4.4e-3 d; χ²ᵣ 4.124, scatter 65.47 min (median error 21.6 min). Flags: excess scatter.

![O − C of Kepler-610 c](figures/Kepler-610_c_oc.svg)

**Velocities:** no velocities.

![Kepler-610 c folded, Kepler](figures/Kepler-610_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-610 b, Kepler-610 c subtracted; 64,545 points over 1459.45 d, white noise 281.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.12804 d | 275 | 2.34 | 8.103 | 22 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 9.5) |
| 70.39073 d | 194.1 | 5.04 | 7.733 | 18 | threshold (inconsistent depths: χ²/dof 10.8) |
| 72.98666 d | 206.5 | 4.21 | 7.513 | 19 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 14, 9.5σ; another planet's transit or a gap's edge?)) |
| 1.520828 d | 26.21 | 3 | 5.544 | 880 | candidate (inconsistent depths: χ²/dof 1.4) |
| 1.55098 d | 51.83 | 0.771 | 5.466 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

