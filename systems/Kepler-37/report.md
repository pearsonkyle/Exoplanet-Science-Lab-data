# Kepler-37

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164652245 | 10 | 2 min, 30 min | 162,601 | 2458683 to 2460559 |
| Kepler | kplr008478994 | 42 | 29 min, 59 s | 1,546,302 | 2454954 to 2456424 |

## Kepler-37 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 9.77) | — | 0.00369 +0.00028 −0.00028 | 89.23 +0.48 −0.38 | 0.372 +0.185 −0.233 | 27.82 +1.02 −0.90 | 3.410 +0.217 −0.349 | 14 +2 −2 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455685.41285 ± 0.00388, P 13.3675726 ± 0.000122 d, 14.3 ppm in the fold.

Kepler fit: 48 of 96 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (220 velocities: HIRES · Weiss 2024, 108; HARPN HARPN · DRS 3.3.12, 112; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 1.039 m/s, mass < 0.008573 M Jup (95%), e 0.404 +0.293 −0.257 (consistent with zero: under 0.865 at 95%). The catalogue: K 0.25 m/s, 0.00248562 M Jup, e 0.098. Also fitted as velocity signals: Kepler-37 e (K 0.9 m/s), Kepler-37 d (K 0.5 m/s), Kepler-37 c (K 0.3 m/s).

![Kepler-37 b folded, Kepler](figures/Kepler-37_b_kepler_fold.svg)

## Kepler-37 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 55 | 7.78 | 0.00887 +0.00015 −0.00015 | 89.31 +0.12 −0.11 | 0.458 +0.058 −0.070 | 38.13 +1.31 −1.31 | 3.832 +0.049 −0.031 | 79 +3 −3 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

Kepler fit: 28 of 55 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 55 times over 3.9 yr; T0 2455727.801919 ± 0.001130, P 21.30189266 ± 7.2e-5 d; χ²ᵣ 3.145, scatter 21.73 min (median error 7.78 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -13570 ± 11500 ms/yr (ΔBIC -0.4002).

![O − C of Kepler-37 c](figures/Kepler-37_c_oc.svg)

**Transits and velocities in one fit** (222 velocities: HIRES · Weiss 2024, 108; HARPN HARPN · DRS 3.3.12, 114; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 0.9441 m/s, mass < 0.009485 M Jup (95%), e 0.250 +0.307 −0.167 (consistent with zero: under 0.679 at 95%). The catalogue: K 0.34 m/s, 0.00409026 M Jup, e 0.099. Also fitted as velocity signals: Kepler-37 e (K 0.9 m/s), Kepler-37 d (K 0.6 m/s), Kepler-37 b (K 0.3 m/s).

![Kepler-37 c folded, Kepler](figures/Kepler-37_c_kepler_fold.svg)

## Kepler-37 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 9.26 | 0.02412 +0.00076 −0.00075 | 89.46 +0.08 −0.07 | 0.546 +0.050 −0.063 | 57.66 +2.19 −1.85 | 4.560 +0.114 −0.099 | 582 +37 −36 | ok, 5 windows |
| Kepler | 33 | 31 | 0.79 | 0.02344 +0.00015 −0.00015 | 89.47 +0.05 −0.05 | 0.544 +0.032 −0.034 | 58.73 +1.49 −1.51 | 4.486 +0.012 −0.010 | 549 +7 −7 | ok, 31 windows |

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 36 times over 14.7 yr; T0 2455724.510185 ± 0.000100, P 39.79223486 ± 9.9e-6 d; χ²ᵣ 0.9905, scatter 2.946 min (median error 0.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): 718.2 ± 323 ms/yr (ΔBIC -1.351).

![O − C of Kepler-37 d](figures/Kepler-37_d_oc.svg)

**Kepler and TESS in one fit** (Kepler 31 transits, TESS 5 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.02344 +0.00018 −0.00019, i 89.47 +0.06 −0.05°, P 39.792235503 d (+9.7e-6 −9.9e-6), converged. Each mission alone: Kepler 0.0234365 ± 0.00015, TESS 0.0241183 ± 0.000757 (0.88σ apart).

**Transits and velocities in one fit** (225 velocities: HIRES · Weiss 2024, 110; HARPN HARPN · DRS 3.3.12, 115; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 1.55 m/s, mass < 0.0172 M Jup (95%), e 0.382 +0.329 −0.173 (consistent with zero: under 0.744 at 95%). The catalogue: K 0.44 m/s, 0.0062927 M Jup, e 0.1. Also fitted as velocity signals: Kepler-37 e (K 1.1 m/s), Kepler-37 c (K 0.5 m/s), Kepler-37 b (K 0.3 m/s).

**Long baseline:** 36 times over 14.71 yr (Kepler 31, TESS 5): dP/dt 718.2 ± 323 ms/yr (ΔBIC -1.351). No flag.

![All published times of Kepler-37 d](figures/Kepler-37_d_baseline.svg)

![Kepler-37 d folded, TESS](figures/Kepler-37_d_tess_fold.svg)

![Kepler-37 d folded, Kepler](figures/Kepler-37_d_kepler_fold.svg)

## Kepler-37 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-37 b, Kepler-37 c, Kepler-37 d, Kepler-37 e, TOI-5980.01 subtracted; 161,891 points over 1875.75 d, white noise 708.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.59032 d | 430.1 | 2.38 | 6.325 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 47.15585 d | 430 | 2.38 | 6.325 | 2 | unstable (single event: one transit carries 63% of the SNR²) |
| 94.3117 d | 429.6 | 2.38 | 6.319 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 78.08882 d | 431.6 | 2.19 | 6.182 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 26.04391 d | 242.3 | 1.17 | 5.218 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-37 b, Kepler-37 c, Kepler-37 d, Kepler-37 e, TOI-5980.01 subtracted; 1,539,968 points over 1470.43 d, white noise 99.64 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.22. Listed: 69.77441 d (67.44 ppm, SNR 22.16, 16 transits); 72.53428 d (95.66 ppm, SNR 20.22, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.60068 d | 115.5 | 3.33 | 24.78 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 59.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.6σ; odd/even depths differ by 15.5σ (22 and 172 ppm): an eclipsing binary at 195.2014 d?) |
| 95.21224 d | 96.83 | 3.47 | 23.61 | 13 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 338.2; odd/even depths differ by 16.0σ; odd/even depths differ by 15.2σ (35 and 160 ppm): an eclipsing binary at 190.4245 d?) |
| 91.78017 d | 87.54 | 3.72 | 22.48 | 13 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 342.5; odd/even depths differ by 21.3σ; odd/even depths differ by 21.0σ (27 and 197 ppm): an eclipsing binary at 183.5603 d?) |
| 80.88128 d | 96.6 | 2.55 | 22.18 | 15 | residue (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 290.5; odd/even depths differ by 14.1σ; odd/even depths differ by 14.0σ (32 and 154 ppm): an eclipsing binary at 161.7626 d?) |
| 69.77441 d | 67.44 | 5.02 | 22.16 | 16 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 62.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.2σ; odd/even depths differ by 17.2σ (115 and 10 ppm): an eclipsing binary at 139.5488 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

