# Kepler-11

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169175503 | 9 | 2 min, 10 min | 119,173 | 2458683 to 2460559 |
| Kepler | kplr006541920 | 45 | 29 min, 59 s | 1,787,009 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 8.483 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | folded (SNR 41.8) | — | 0.01593 +0.00038 −0.00045 | 88.84 +0.53 −0.34 | 0.366 +0.091 −0.159 | 18.15 +0.76 −0.71 | 4.106 +0.085 −0.068 | 254 +12 −14 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455692.78395 ± 0.00366, P 10.3040635 ± 0.0000896 d, 235 ppm in the fold.

Kepler fit: 42 of 125 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.01583 +0.00119 −0.00136, i 88.81 +0.70 −0.44°, b 0.385 +0.142 −0.228, a/R★ 18.60 +0.21 −0.29 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 13770 m/s, mass < 156.9 M Jup (95%), e held. The catalogue: K 2.21135 m/s, 0.006 M Jup, e 0.045.

![Kepler-11 b folded, Kepler](figures/Kepler-11_b_kepler_fold.svg)

## Kepler-11 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | 90 | 4.87 | 0.02564 +0.00028 −0.00026 | 89.13 +0.43 −0.31 | 0.309 +0.095 −0.146 | 20.93 +0.77 −0.78 | 4.531 +0.024 −0.024 | 657 +15 −13 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 87 windows (the model integrates over the longer exposure).

Kepler fit: 45 of 90 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 90 times over 3.9 yr; T0 2455752.672209 ± 0.000525, P 13.02491785 ± 1.7e-5 d; χ²ᵣ 2.642, scatter 7.805 min (median error 4.87 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 230.79 d, half-amplitude 6.955 ± 0.656 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.39e-10.

![O − C of Kepler-11 c](figures/Kepler-11_c_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.02556 +0.00051 −0.00049, i 89.61 +0.25 −0.25°, b 0.146 +0.094 −0.092, a/R★ 21.75 +0.24 −0.34 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 11810 m/s, mass < 146.4 M Jup (95%), e held. The catalogue: K 3.05805 m/s, 0.009 M Jup, e 0.026.

![Kepler-11 c folded, Kepler](figures/Kepler-11_c_kepler_fold.svg)

## Kepler-11 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 54 | 4.64 | 0.02823 +0.00033 −0.00032 | 89.41 +0.31 −0.21 | 0.313 +0.095 −0.159 | 30.55 +1.15 −1.18 | 5.541 +0.029 −0.029 | 797 +19 −18 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 53 windows (the model integrates over the longer exposure).

**All missions on one line:** 54 times over 3.9 yr; T0 2455798.192051 ± 0.000735, P 22.68714797 ± 4.2e-5 d; χ²ᵣ 2.802, scatter 9.568 min (median error 4.64 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 3754 ± 7330 ms/yr (ΔBIC 3.254).

![O − C of Kepler-11 d](figures/Kepler-11_d_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.02851 +0.00047 −0.00044, i 89.69 +0.17 −0.16°, b 0.171 +0.087 −0.093, a/R★ 31.48 +0.35 −0.49 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 17560 m/s, mass < 282.1 M Jup (95%), e held. The catalogue: K 0.01712 m/s, 0.023 M Jup, e 0.004.

![Kepler-11 d folded, Kepler](figures/Kepler-11_d_kepler_fold.svg)

## Kepler-11 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | 37 | 2.99 | 0.03731 +0.00036 −0.00034 | 88.88 +0.05 −0.05 | 0.771 +0.014 −0.016 | 39.27 +1.11 −1.09 | 4.343 +0.032 −0.029 | 1392 +27 −25 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**All missions on one line:** 37 times over 3.9 yr; T0 2455723.057502 ± 0.000839, P 31.99547751 ± 6.9e-5 d; χ²ᵣ 6.159, scatter 8.594 min (median error 2.99 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1166 ± 11400 ms/yr (ΔBIC 3.547).

![O − C of Kepler-11 e](figures/Kepler-11_e_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.03723 +0.00042 −0.00041, i 88.89 +0.02 −0.03°, b 0.770 +0.009 −0.007, a/R★ 39.59 +0.44 −0.62 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 17730 m/s, mass < 327.9 M Jup (95%), e held. The catalogue: K 1.61636 m/s, 0.025 M Jup, e 0.012.

![Kepler-11 e folded, Kepler](figures/Kepler-11_e_kepler_fold.svg)

## Kepler-11 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | 27 | 8.92 | 0.02279 +0.00032 −0.00032 | 89.37 +0.09 −0.08 | 0.539 +0.048 −0.061 | 49.13 +2.10 −1.87 | 6.297 +0.065 −0.054 | 519 +15 −15 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 27 times over 4.0 yr; T0 2455711.640762 ± 0.002630, P 46.68594308 ± 3.2e-4 d; χ²ᵣ 5.159, scatter 19.86 min (median error 8.92 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 545.02 d, half-amplitude 27.49 ± 2.63 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.33e-8.

![O − C of Kepler-11 f](figures/Kepler-11_f_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.02210 +0.00065 −0.00069, i 89.48 +0.05 −0.05°, b 0.461 +0.040 −0.046, a/R★ 50.94 +0.56 −0.80 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 24730 m/s, mass < 583.5 M Jup (95%), e held. The catalogue: K 3.30998 m/s, 0.006 M Jup, e 0.013.

![Kepler-11 f folded, Kepler](figures/Kepler-11_f_kepler_fold.svg)

## Kepler-11 g

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 4.02 | 0.03014 +0.00026 −0.00027 | 89.94 +0.04 −0.07 | 0.071 +0.086 −0.047 | 82.80 +0.58 −0.73 | 9.642 +0.055 −0.054 | 908 +16 −16 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 12 times over 3.6 yr; T0 2455830.559227 ± 0.000810, P 118.37863653 ± 2.6e-4 d; χ²ᵣ 0.9098, scatter 3.359 min (median error 4.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 54830 ± 42700 ms/yr (ΔBIC 0.834).

![O − C of Kepler-11 g](figures/Kepler-11_g_oc.svg)

**All 6 planets of the star in one fit** (Kepler; one stellar density, 1.147 +0.038 −0.053 g/cm³, every a/R★ from it): Rp/R★ 0.02990 +0.00037 −0.00036, i 89.91 +0.05 −0.06°, b 0.149 +0.090 −0.088, a/R★ 94.72 +1.05 −1.49 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-11 e and Kepler-11 g alone give stellar densities 3.7σ apart (1.12 and 0.766 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 3037 m/s, mass < 73.52 M Jup (95%), e held. The catalogue: K 0.0136 m/s, 0.079 M Jup, e 0.15.

![Kepler-11 g folded, Kepler](figures/Kepler-11_g_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-11 b, Kepler-11 c, Kepler-11 d, Kepler-11 e, Kepler-11 f, Kepler-11 g subtracted; 118,698 points over 1875.85 d, white noise 9218 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.45981 d | 12480 | 3.41 | 9.571 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 0.7180729 d | 680.4 | 2.38 | 7.712 | 316 | threshold (inconsistent depths: χ²/dof 2.1) |
| 0.957426 d | 706 | 2.59 | 7.265 | 238 | alias (inconsistent depths: χ²/dof 1.9) |
| 2.157131 d | 899.2 | 2.99 | 6.592 | 104 | candidate (inconsistent depths: χ²/dof 2.4) |
| 1.196767 d | 796.5 | 2.06 | 6.492 | 191 | candidate (inconsistent depths: χ²/dof 2.0) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-11 b, Kepler-11 c, Kepler-11 d, Kepler-11 e, Kepler-11 f, Kepler-11 g subtracted; 1,781,963 points over 1459.46 d, white noise 839.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.45167 d | 131.6 | 2.43 | 7.795 | 23 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 17, 8.8σ; another planet's transit or a gap's edge?)) |
| 64.43531 d | 85.22 | 4.27 | 6.493 | 21 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 11.6σ; another planet's transit or a gap's edge?)) |
| 93.36788 d | 70.9 | 8.89 | 6.45 | 14 | residue |
| 55.48513 d | 76.61 | 5 | 6.316 | 21 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 17, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ (113 and 36 ppm): an eclipsing binary at 110.9703 d?) |
| 9.538849 d | 51.72 | 1.34 | 5.317 | 128 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-11 b, Kepler-11 c, Kepler-11 d, Kepler-11 e, Kepler-11 f, Kepler-11 g subtracted; 1,901,412 points over 5594.7 d, white noise 860.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.11519 d | 109.5 | 2.63 | 6.609 | 27 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 17, 9.7σ; another planet's transit or a gap's edge?)) |
| 6.225988 d | 33.19 | 1.16 | 3.963 | 236 |  |
| 1.913557 d | 16.32 | 1.47 | 3.963 | 776 |  (one transit deviates (epoch 518, 10.0σ; another planet's transit or a gap's edge?)) |
| 17.03314 d | 31.31 | 3.25 | 3.934 | 88 |  |
| 1.435597 d | 11.02 | 2.22 | 3.848 | 1036 |  (inconsistent depths: χ²/dof 1.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

