# HD 28109

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29781292 | 44 | 2 min | 735,988 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 44 sectors; 5-95 % range 0.5675 ppt. ZTF: none (south of its sky, or too bright).

## HD 28109 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 18.2) | — | 0.01769 +0.00089 −0.00081 | 87.94 +0.08 −0.09 | 0.926 +0.008 −0.009 | 25.74 +0.93 −0.88 | 2.872 +0.100 −0.102 | 313 +32 −28 | ok, 42 windows |

TESS: too shallow to time transit by transit; all 59 transits folded at one period: T0 2459695.38277 ± 0.00231, P 22.8910192 ± 0.0000674 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 0.636 +0.052 −0.049 g/cm³, every a/R★ from it): Rp/R★ 0.01703 +0.00100 −0.00101, i 87.94 +0.07 −0.07°, b 0.938 +0.008 −0.014, a/R★ 26.02 +0.69 −0.69.

**Transits and velocities in one fit** (81 velocities: HARPS post-2015, 37; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 44; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 8.82 m/s, mass < 0.05392 M Jup (95%), e 0.712 +0.140 −0.260, ω 113.1 +39.9 −40.6°. The catalogue: K 1.22 m/s, 0.01950738 M Jup, e 0.0071. Also fitted as velocity signals: HD 28109 c (K 1.0 m/s), HD 28109 d (K 0.9 m/s).

![HD 28109 b folded, TESS](figures/HD_28109_b_tess_fold.svg)

## HD 28109 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 20 | 5.75 | 0.02657 +0.00030 −0.00033 | 89.62 +0.20 −0.14 | 0.307 +0.097 −0.157 | 46.61 +1.61 −1.72 | 8.965 +0.079 −0.076 | 706 +16 −17 | ok, 20 windows |

**All missions on one line:** 20 times over 7.4 yr; T0 2459457.223649 ± 0.018000, P 55.99569647 ± 1.1e-3 d; χ²ᵣ 394.9, scatter 114.2 min (median error 5.75 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -427700 ± 101000 ms/yr (ΔBIC -7083).

![O − C of HD 28109 c](figures/HD_28109_c_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 0.636 +0.052 −0.049 g/cm³, every a/R★ from it): Rp/R★ 0.02648 +0.00041 −0.00042, i 89.59 +0.11 −0.09°, b 0.335 +0.068 −0.084, a/R★ 47.25 +1.25 −1.25.

**Transits and velocities in one fit** (82 velocities: HARPS post-2015, 38; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 44; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 2.251 m/s, mass < 0.04698 M Jup (95%), e 0.137 +0.174 −0.102 (consistent with zero: under 0.446 at 95%). The catalogue: K 1.35 m/s, 0.02894644 M Jup, e 0.0039. Also fitted as velocity signals: HD 28109 d (K 1.0 m/s), HD 28109 b (K 1.6 m/s).

![HD 28109 c folded, TESS](figures/HD_28109_c_tess_fold.svg)

## HD 28109 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 7 | 13.4 | 0.02011 +0.00046 −0.00046 | 89.78 +0.14 −0.12 | 0.245 +0.118 −0.150 | 61.92 +1.60 −1.83 | 10.321 +0.197 −0.200 | 404 +19 −18 | ok, 7 windows |

**All missions on one line:** 7 times over 6.5 yr; T0 2458777.004432 ± 0.056100, P 84.28183279 ± 8.5e-3 d; χ²ᵣ 263.9, scatter 253.8 min (median error 13.4 min). Flags: excess scatter.

![O − C of HD 28109 d](figures/HD_28109_d_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 0.636 +0.052 −0.049 g/cm³, every a/R★ from it): Rp/R★ 0.02081 +0.00050 −0.00050, i 89.84 +0.10 −0.12°, b 0.170 +0.125 −0.111, a/R★ 62.05 +1.65 −1.64.

**Transits and velocities in one fit** (82 velocities: HARPS post-2015, 38; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 44; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 2.02 m/s, mass < 0.04699 M Jup (95%), e 0.177 +0.267 −0.132 (consistent with zero: under 0.637 at 95%). The catalogue: K 1.24 m/s, 0.01824884 M Jup, e 0.0054. Also fitted as velocity signals: HD 28109 c (K 0.9 m/s), HD 28109 b (K 1.6 m/s).

![HD 28109 d folded, TESS](figures/HD_28109_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 28109 b, HD 28109 c, HD 28109 d, TOI-282.02 subtracted; 729,758 points over 2720.54 d, white noise 586.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.85665 d | 123.1 | 6.39 | 7.703 | 11 | unstable (inconsistent depths: χ²/dof 8.1) |
| 67.16331 d | 116.7 | 4.81 | 7.435 | 14 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 12.0) |
| 29.95316 d | 87.43 | 2.26 | 5.972 | 35 | candidate (inconsistent depths: χ²/dof 2.8) |
| 80.90041 d | 110.2 | 3.78 | 5.805 | 12 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 33, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (164 and 38 ppm): an eclipsing binary at 161.8008 d?) |
| 27.03783 d | 63.93 | 3.87 | 5.53 | 34 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 96, 8.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

