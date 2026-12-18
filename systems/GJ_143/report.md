# GJ 143

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279741379 | 15 | 2 min | 251,372 | 2458325 to 2460988 |

## GJ 143 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 1.62 | 0.03766 +0.00040 −0.00040 | 89.28 +0.06 −0.06 | 0.689 +0.027 −0.031 | 59.03 +2.14 −2.20 | 3.325 +0.025 −0.022 | 1418 +30 −30 | ok, 12 windows |

**All missions on one line:** 12 times over 7.2 yr; T0 2459703.622652 ± 0.000578, P 35.61343673 ± 2.4e-5 d; χ²ᵣ 4.032, scatter 8.393 min (median error 1.62 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2595 ± 1940 ms/yr (ΔBIC -4.714).

![O − C of GJ 143 b](figures/GJ_143_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.173 +0.259 −0.341 g/cm³, every a/R★ from it): Rp/R★ 0.03822 +0.00037 −0.00035, i 89.30 +0.03 −0.05°, b 0.731 +0.024 −0.017, a/R★ 59.69 +1.59 −2.21.

**Transits and velocities in one fit** (81 velocities: CORALIE98 CORALIE · DRS 3.3.12, 10; HARPS pre-2015, 53; CORALIE07 CORALIE · DRS 3.3.12, 4; HARPS post-2015, 4; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 10; left out as too coarse for this planet: CORAVEL · Baranne 1979, Gaia RVS): K 7.19 +0.50 −0.49 m/s, mass 0.0907 +0.0075 −0.0067 M Jup (28.8 M⊕), e 0.244 +0.070 −0.073, ω 70.4 +13.0 −12.6°. The catalogue: K 6.24 m/s, 0.08149051 M Jup, e 0.122. Also fitted as velocity signals: HD 21749 c (K 0.5 m/s).

![GJ 143 b folded, TESS](figures/GJ_143_b_tess_fold.svg)

## HD 21749 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 15.1) | — | 0.01293 +0.00054 −0.00050 | 88.72 +0.37 −0.25 | 0.463 +0.074 −0.123 | 20.74 +0.82 −0.72 | 2.582 +0.102 −0.076 | 167 +14 −13 | ok, 45 windows |

TESS: too shallow to time transit by transit; all 61 transits folded at one period: T0 2459656.54251 ± 0.00223, P 7.7897735 ± 0.0000226 d, 157 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.173 +0.259 −0.341 g/cm³, every a/R★ from it): Rp/R★ 0.01264 +0.00067 −0.00057, i 88.98 +0.62 −0.39°, b 0.385 +0.136 −0.231, a/R★ 21.67 +0.58 −0.80.

**Transits and velocities in one fit** (62 velocities: HARPS pre-2015, 52; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 10; left out as too coarse for this planet: CORAVEL · Baranne 1979, CORALIE98 CORALIE · DRS 3.3.12, CORALIE07 CORALIE · DRS 3.3.12, Gaia RVS, HARPS post-2015): the amplitude is not measured: K < 2.373 m/s, mass < 0.01234 M Jup (95%), e 0.249 +0.512 −0.165 (consistent with zero: under 0.904 at 95%). The catalogue: K 0.57 m/s, 0.00449928 M Jup, e 0.25. Also fitted as velocity signals: GJ 143 b (K 6.5 m/s).

![HD 21749 c folded, TESS](figures/HD_21749_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 143 b, HD 21749 c subtracted; 250,081 points over 2662.95 d, white noise 366.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.59704 d | 1288 | 3.61 | 21.16 | 2 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 12.5σ (910 and 2820 ppm): an eclipsing binary at 199.1941 d?) |
| 82.79696 d | 2775 | 1.57 | 19.8 | 1 |  (1 transit with data) |
| 78.4007 d | 651.8 | 2.53 | 15.86 | 4 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 10, -11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.7σ; odd/even depths differ by 15.3σ (1264 and 19 ppm): an eclipsing binary at 156.8014 d?) |
| 40.28759 d | 775.4 | 0.805 | 14.37 | 5 | unstable (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 123.4; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (1064 and 479 ppm): an eclipsing binary at 80.5752 d?) |
| 59.73398 d | 474.5 | 2.41 | 13.73 | 5 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 78.9; odd/even depths differ by 10.0σ; odd/even depths differ by 10.0σ (754 and 47 ppm): an eclipsing binary at 119.4680 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

