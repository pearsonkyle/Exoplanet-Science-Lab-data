# TOI-201

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350618622 | 38 | 2 min, 3 min | 618,963 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 37 sectors; 5-95 % range 0.7637 ppt. ZTF: none (south of its sky, or too bright).

## TOI-201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 0.63 | 0.07936 +0.00028 −0.00026 | 88.85 +0.02 −0.02 | 0.735 +0.005 −0.007 | 50.48 +0.48 −0.39 | 4.790 +0.011 −0.011 | 6298 +44 −41 | ok, 20 windows |

**All missions on one line:** 20 times over 7.3 yr; T0 2459700.514419 ± 0.001140, P 52.97866159 ± 6.6e-5 d; χ²ᵣ 130.2, scatter 6.521 min (median error 0.63 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 11820 ± 5840 ms/yr (ΔBIC -531).

![O − C of TOI-201 b](figures/TOI-201_b_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.462 +0.021 −0.021 g/cm³, every a/R★ from it): Rp/R★ 0.07972 +0.00026 −0.00026, i 89.24 +0.01 −0.01°, b 0.801 +0.003 −0.003, a/R★ 60.09 +0.28 −0.29 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (42 velocities: HARPS post-2015, 42; left out as too coarse for this planet: CORALIE14 CORALIE · DRS 3.3.12): the amplitude is not measured: K < 20.21 m/s, mass < 0.4282 M Jup (95%), e 0.332 +0.055 −0.044, ω 122.8 +14.3 −22.0°. The catalogue: K 28.05 m/s, 0.51600171 M Jup, e 0.275. Also fitted as velocity signals: TOI-201 c (K 100.5 m/s), TOI-201 d (K 2.7 m/s).

![TOI-201 b folded, TESS](figures/TOI-201_b_tess_fold.svg)

## TOI-201 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.29 | 0.07324 +0.00078 −0.00092 | 89.90 +0.02 −0.02 | 0.417 +0.063 −0.097 | 719.28 +22.32 −20.50 | 13.966 +0.359 −0.236 | 5364 +114 −134 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.462 +0.021 −0.021 g/cm³, every a/R★ from it): Rp/R★ 0.07936 +0.00053 −0.00054, i 89.94 +0.00 −0.00°, b 0.862 +0.004 −0.004, a/R★ 864.26 +4.07 −4.12 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (53 velocities: CORALIE14 CORALIE · DRS 3.3.12, 11; HARPS post-2015, 42): the amplitude is not measured: K < 3292 m/s, mass < 158.1 M Jup (95%), e 0.760 +0.065 −0.112, ω 25.1 +32.4 −17.3°. The catalogue: K 251.88 m/s, 15.70029579 M Jup, e 0.651. Also fitted as velocity signals: TOI-201 b (K 15.4 m/s), TOI-201 d (K 5.5 m/s).

![TOI-201 c folded, TESS](figures/TOI-201_c_tess_fold.svg)

## TOI-201 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | folded (SNR 13.9) | — | 0.00996 +0.00043 −0.00046 | 88.40 +0.81 −0.64 | 0.324 +0.119 −0.164 | 11.51 +0.31 −0.37 | 3.711 +0.117 −0.134 | 99 +9 −9 | ok, 75 windows |

TESS: too shallow to time transit by transit; all 192 transits folded at one period: T0 2459684.27073 ± 0.00311, P 5.8492698 ± 0.0000232 d, 84.3 ppm in the fold.

TESS fit: 75 of 149 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.462 +0.021 −0.021 g/cm³, every a/R★ from it): Rp/R★ 0.00956 +0.00118 −0.00112, i 89.07 +0.60 −0.71°, b 0.225 +0.172 −0.145, a/R★ 13.83 +0.07 −0.07 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (42 velocities: HARPS post-2015, 42; left out as too coarse for this planet: CORALIE14 CORALIE · DRS 3.3.12): the amplitude is not measured: K < 59.3 m/s, mass < 0.4214 M Jup (95%), e 0.722 +0.056 −0.063, ω 332.0 +10.4 −11.6°. Also fitted as velocity signals: TOI-201 c (K 99.4 m/s), TOI-201 b (K 8.8 m/s).

![TOI-201 d folded, TESS](figures/TOI-201_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-201 b, TOI-201 c, TOI-201 d subtracted; 616,208 points over 2720.54 d, white noise 490.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.10867 d | 247.2 | 4.23 | 7.5 | 5 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.4σ (154 and 473 ppm): an eclipsing binary at 190.2173 d?) |
| 60.71129 d | 135.6 | 3.64 | 6.915 | 14 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 9.4; odd/even depths differ by 5.0σ; odd/even depths differ by 4.8σ (277 and 75 ppm): an eclipsing binary at 121.4226 d?) |
| 67.02346 d | 109.6 | 3.75 | 5.681 | 15 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 26, 9.1σ; another planet's transit or a gap's edge?)) |
| 62.17042 d | 157.5 | 1.63 | 5.614 | 14 | unstable |
| 55.15054 d | 121.7 | 2.66 | 5.196 | 13 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 32, 18.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (21 and 248 ppm): an eclipsing binary at 110.3011 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

