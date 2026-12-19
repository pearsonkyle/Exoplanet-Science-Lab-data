# Kepler-152

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158387462 | 4 | 2 min | 68,291 | 2460313 to 2460533 |
| Kepler | kplr006508221 | 18 | 29 min, 59 s | 327,057 | 2454965 to 2456424 |

## Kepler-152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | 57 | 3.71 | 0.03637 +0.00048 −0.00051 | 89.50 +0.25 −0.17 | 0.320 +0.095 −0.154 | 36.76 +1.40 −1.40 | 3.729 +0.032 −0.030 | 1323 +36 −37 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 57 times over 3.9 yr; T0 2455637.913554 ± 0.000324, P 18.20796107 ± 1.6e-5 d; χ²ᵣ 0.8746, scatter 3.717 min (median error 3.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.9 ± 2740 ms/yr (ΔBIC 4.043).

![O − C of Kepler-152 b](figures/Kepler-152_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.858 +0.296 −0.285 g/cm³, every a/R★ from it): Rp/R★ 0.03645 +0.00046 −0.00043, i 89.50 +0.20 −0.16°, b 0.323 +0.086 −0.123, a/R★ 36.86 +1.23 −1.27.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 18990 m/s, mass < 244.5 M Jup (95%), e held.

![Kepler-152 b folded, Kepler](figures/Kepler-152_b_kepler_fold.svg)

## Kepler-152 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 13 | 5.51 | 0.03441 +0.00064 −0.00065 | 89.56 +0.02 −0.03 | 0.802 +0.019 −0.020 | 104.92 +3.66 −3.85 | 4.195 +0.088 −0.080 | 1184 +44 −45 | ok, 13 windows |

**All missions on one line:** 13 times over 3.9 yr; T0 2455604.566536 ± 0.001060, P 88.25544990 ± 2.4e-4 d; χ²ᵣ 1.03, scatter 5.627 min (median error 5.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 27500 ± 41900 ms/yr (ΔBIC 2.121).

![O − C of Kepler-152 c](figures/Kepler-152_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.858 +0.296 −0.285 g/cm³, every a/R★ from it): Rp/R★ 0.03442 +0.00055 −0.00053, i 89.57 +0.02 −0.02°, b 0.800 +0.018 −0.016, a/R★ 105.58 +3.52 −3.64.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 20050 m/s, mass < 517.4 M Jup (95%), e held.

![Kepler-152 c folded, Kepler](figures/Kepler-152_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-152 b, Kepler-152 c subtracted; 67,909 points over 220.272 d, white noise 14610 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.67684 d | 25370 | 0.708 | 7.759 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |
| 7.193306 d | 13850 | 0.41 | 6.622 | 9 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 15.7) |
| 0.6119365 d | 3512 | 0.32 | 6.587 | 158 | candidate (inconsistent depths: χ²/dof 3.6) |
| 14.55121 d | 12230 | 1.03 | 6.445 | 5 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?)) |
| 27.2352 d | 14810 | 0.694 | 6.352 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (7333 and 23603 ppm): an eclipsing binary at 54.4704 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-152 b, Kepler-152 c subtracted; 326,200 points over 1459.45 d, white noise 203.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.74773 d | 99.18 | 1.66 | 8.664 | 112 | threshold |
| 85.19536 d | 280.8 | 1.34 | 7.557 | 11 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.1) |
| 49.34093 d | 193.1 | 1.43 | 7.085 | 22 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, 9.4σ; another planet's transit or a gap's edge?)) |
| 19.4956 d | 136.7 | 1.13 | 6.955 | 24 | alias |
| 72.34572 d | 199.1 | 2.16 | 6.946 | 14 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 13, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

