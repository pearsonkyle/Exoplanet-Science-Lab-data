# Kepler-1321

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009837661 | 8 | 29 min, 59 s | 63,890 | 2455372 to 2456424 |

## Kepler-1321 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 52 | 51 | 5.97 | 0.07896 +0.00151 −0.00127 | 88.06 +0.21 −0.21 | 0.786 +0.030 −0.038 | 23.26 +1.49 −1.47 | 2.713 +0.062 −0.067 | 6235 +240 −199 | ok, 51 windows |

**All missions on one line:** 51 times over 2.8 yr; T0 2455996.345413 ± 0.000764, P 11.12830123 ± 2.8e-5 d; χ²ᵣ 1.873, scatter 8.221 min (median error 5.97 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6712 ± 5920 ms/yr (ΔBIC 1.525).

![O − C of Kepler-1321 b](figures/Kepler-1321_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.971 +0.335 −0.321 g/cm³, every a/R★ from it): Rp/R★ 0.07900 +0.00137 −0.00125, i 88.10 +0.17 −0.19°, b 0.778 +0.029 −0.030, a/R★ 23.46 +1.26 −1.35 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-1321 b folded, Kepler](figures/Kepler-1321_b_kepler_fold.svg)

## Kepler-1321 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 242 | folded (SNR 30.9) | — | 0.04212 +0.00114 −0.00109 | 84.53 +0.78 −0.77 | 0.713 +0.052 −0.061 | 7.51 +0.53 −0.50 | 1.733 +0.048 −0.048 | 1774 +97 −90 | ok, 241 windows |

Kepler: too shallow to time transit by transit; all 267 transits folded at one period: T0 2455899.27184 ± 0.00138, P 2.2264977 ± 0.0000101 d, 1550 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.971 +0.335 −0.321 g/cm³, every a/R★ from it): Rp/R★ 0.04225 +0.00122 −0.00131, i 85.16 +0.68 −0.65°, b 0.674 +0.053 −0.064, a/R★ 8.02 +0.43 −0.46 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-1321 c folded, Kepler](figures/Kepler-1321_c_kepler_fold.svg)

## Kepler-1321 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 94 | folded (SNR 16.1) | — | 0.03360 +0.00127 −0.00135 | 87.70 +0.66 −0.49 | 0.566 +0.086 −0.140 | 14.18 +1.04 −0.89 | 2.672 +0.126 −0.118 | 1129 +87 −89 | ok, 93 windows |

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455900.16175 ± 0.00234, P 5.7208410 ± 0.000044 d, 996 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.971 +0.335 −0.321 g/cm³, every a/R★ from it): Rp/R★ 0.03322 +0.00127 −0.00118, i 88.14 +0.63 −0.49°, b 0.490 +0.098 −0.155, a/R★ 15.05 +0.81 −0.87 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-1321 d folded, Kepler](figures/Kepler-1321_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1321 b, Kepler-1321 c, Kepler-1321 d subtracted; 63,641 points over 1051.5 d, white noise 1244 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.43677 d | 2422 | 1.24 | 6.74 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 10, 5.7σ; another planet's transit or a gap's edge?)) |
| 97.22566 d | 2103 | 2.14 | 6.381 | 4 | candidate |
| 15.84236 d | 1038 | 0.894 | 5.943 | 2 | alias |
| 0.7060231 d | 554.9 | 0.141 | 5.906 | 38 | candidate |
| 41.59773 d | 1560 | 0.924 | 5.668 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

