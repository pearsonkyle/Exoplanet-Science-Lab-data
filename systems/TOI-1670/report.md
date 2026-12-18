# TOI-1670

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441739020 | 41 | 30 min, 2 min | 637,941 | 2458683 to 2460663 |

## TOI-1670 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | folded (SNR 18.7) | — | 0.01724 +0.00057 −0.00052 | 87.15 +0.13 −0.13 | 0.848 +0.013 −0.015 | 17.06 +0.53 −0.54 | 2.768 +0.067 −0.065 | 297 +20 −18 | ok, not converged, 81 windows |

TESS: too shallow to time transit by transit; all 107 transits folded at one period: T0 2459677.53844 ± 0.00237, P 10.9837432 ± 0.0000455 d, 235 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.932 +0.044 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.01624 +0.00079 −0.00091, i 87.62 +0.18 −0.14°, b 0.751 +0.039 −0.054, a/R★ 18.11 +0.28 −0.27.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 852 m/s, mass < 8.607 M Jup (95%), e held.

![TOI-1670 b folded, TESS](figures/TOI-1670_b_tess_fold.svg)

## TOI-1670 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 21 | 1.15 | 0.07633 +0.00031 −0.00031 | 88.82 +0.03 −0.03 | 0.761 +0.009 −0.008 | 40.50 +0.55 −0.53 | 5.364 +0.020 −0.021 | 5826 +47 −47 | ok, not converged, 21 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 21 times over 5.1 yr; T0 2459728.883963 ± 0.000476, P 40.75008205 ± 3.3e-5 d; χ²ᵣ 7.093, scatter 3.108 min (median error 1.15 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -5336 ± 4110 ms/yr (ΔBIC -8.903).

![O − C of TOI-1670 c](figures/TOI-1670_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.932 +0.044 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.07654 +0.00037 −0.00035, i 88.98 +0.03 −0.03°, b 0.772 +0.009 −0.010, a/R★ 43.41 +0.68 −0.66.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 403.6 m/s, mass < 7.738 M Jup (95%), e held. The catalogue: K 32.7 m/s, 0.63 M Jup, e 0.09.

![TOI-1670 c folded, TESS](figures/TOI-1670_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1670 b, TOI-1670 c, TOI-1670.03 subtracted; 635,054 points over 1979.4 d, white noise 788.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.42291 d | 104.2 | 7.48 | 6.945 | 18 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 31, 6.5σ; another planet's transit or a gap's edge?)) |
| 92.72629 d | 140 | 5.66 | 5.917 | 10 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 19, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 51.65303 d | 234.3 | 1.32 | 5.422 | 15 | alias (inconsistent depths: χ²/dof 4.8) |
| 45.79016 d | 178.2 | 1.7 | 5.035 | 18 | unstable |
| 65.81407 d | 93.36 | 7.12 | 5.025 | 13 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 17, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

