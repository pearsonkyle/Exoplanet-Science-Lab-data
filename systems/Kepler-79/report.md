# Kepler-79

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239306681 | 9 | 2 min, 10 min | 117,070 | 2458683 to 2460559 |
| Kepler | kplr008394721 | 45 | 29 min, 59 s | 1,787,018 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 11.87 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-79 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | 85 | 9.23 | 0.02405 +0.00034 −0.00036 | 88.88 +0.49 −0.34 | 0.378 +0.090 −0.156 | 19.30 +0.98 −0.89 | 5.091 +0.051 −0.055 | 578 +17 −17 | ok, not converged, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 82 windows (the model integrates over the longer exposure).

Kepler fit: 43 of 85 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 85 times over 4.0 yr; T0 2455711.271316 ± 0.000683, P 13.48458795 ± 2.4e-5 d; χ²ᵣ 1.276, scatter 9.997 min (median error 9.23 min). Flags: periodic candidate.

Strongest period in the O − C: 829.63 d, half-amplitude 8.72 ± 1.23 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.38e-9.

![O − C of Kepler-79 b](figures/Kepler-79_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.748 +0.033 −0.062 g/cm³, every a/R★ from it): Rp/R★ 0.02541 +0.00062 −0.00064, i 89.14 +0.35 −0.28°, b 0.290 +0.088 −0.118, a/R★ 19.30 +0.28 −0.55.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 28660 m/s, mass < 484.3 M Jup (95%), e held.

![Kepler-79 b folded, Kepler](figures/Kepler-79_b_kepler_fold.svg)

## Kepler-79 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.79) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | 47 | 7.79 | 0.02572 +0.00031 −0.00027 | 89.49 +0.28 −0.24 | 0.280 +0.114 −0.154 | 31.03 +0.98 −1.31 | 6.833 +0.039 −0.036 | 662 +16 −14 | ok, not converged, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.79; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 45 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 47 times over 3.8 yr; T0 2455733.893414 ± 0.001350, P 27.40229532 ± 9.6e-5 d; χ²ᵣ 3.147, scatter 15.74 min (median error 7.79 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 898.42 d, half-amplitude 14.59 ± 1.63 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00000122.

![O − C of Kepler-79 c](figures/Kepler-79_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.748 +0.033 −0.062 g/cm³, every a/R★ from it): Rp/R★ 0.02562 +0.00050 −0.00048, i 89.68 +0.21 −0.25°, b 0.171 +0.128 −0.114, a/R★ 30.96 +0.45 −0.88.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 24990 m/s, mass < 540.2 M Jup (95%), e held.

![Kepler-79 c folded, Kepler](figures/Kepler-79_c_kepler_fold.svg)

## Kepler-79 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 5.16) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 26 | 2.26 | 0.04978 +0.00029 −0.00023 | 89.77 +0.15 −0.16 | 0.178 +0.112 −0.116 | 45.68 +0.64 −1.21 | 8.584 +0.026 −0.025 | 2478 +29 −23 | ok, not converged, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 26 times over 3.9 yr; T0 2455773.107598 ± 0.001240, P 52.09082724 ± 1.6e-4 d; χ²ᵣ 14.62, scatter 8.665 min (median error 2.26 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -22080 ± 27100 ms/yr (ΔBIC -6.43).

![O − C of Kepler-79 d](figures/Kepler-79_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.748 +0.033 −0.062 g/cm³, every a/R★ from it): Rp/R★ 0.05025 +0.00042 −0.00040, i 89.77 +0.13 −0.15°, b 0.190 +0.115 −0.107, a/R★ 47.51 +0.69 −1.34.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 9519 m/s, mass < 227.5 M Jup (95%), e held.

![Kepler-79 d folded, Kepler](figures/Kepler-79_d_kepler_fold.svg)

## Kepler-79 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 15.1) | — | 0.02464 +0.00188 −0.00160 | 89.14 +0.04 −0.04 | 0.957 +0.006 −0.007 | 63.37 +2.80 −2.36 | 3.565 +0.182 −0.157 | 607 +96 −76 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 18 transits folded at one period: T0 2455702.11592 ± 0.00242, P 81.0642762 ± 0.000466 d, 372 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.748 +0.033 −0.062 g/cm³, every a/R★ from it): Rp/R★ 0.02354 +0.00103 −0.00104, i 89.14 +0.01 −0.03°, b 0.958 +0.005 −0.005, a/R★ 63.80 +0.93 −1.80.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 122700 m/s, mass < 18540 M Jup (95%), e held.

![Kepler-79 e folded, Kepler](figures/Kepler-79_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-79 b, Kepler-79 c, Kepler-79 d, Kepler-79 e subtracted; 116,597 points over 1875.85 d, white noise 11350 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.13982 d | 10820 | 6.39 | 9.275 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 94.48234 d | 6546 | 4.59 | 7.962 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (4014 and 10624 ppm): an eclipsing binary at 188.9647 d?) |
| 87.26667 d | 7169 | 3.87 | 7.888 | 2 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (4527 and 10861 ppm): an eclipsing binary at 174.5333 d?) |
| 83.78997 d | 6186 | 4.53 | 7.873 | 3 | unstable (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (3669 and 10675 ppm): an eclipsing binary at 167.5799 d?) |
| 61.81575 d | 6015 | 4.23 | 7.795 | 4 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-79 b, Kepler-79 c, Kepler-79 d, Kepler-79 e subtracted; 1,782,422 points over 1459.46 d, white noise 1066 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.28145 d | 126.1 | 1.97 | 7.184 | 47 | residue (one transit deviates (epoch 38, 5.5σ; another planet's transit or a gap's edge?)) |
| 1.591551 d | 60.01 | 0.39 | 6.364 | 764 | alias (inconsistent depths: χ²/dof 1.2) |
| 29.48815 d | 58.89 | 7.47 | 6.161 | 43 | alias (inconsistent depths: χ²/dof 2.5) |
| 0.7965716 d | 32.84 | 0.481 | 5.471 | 1532 | candidate (one transit deviates (epoch 1207, 8.4σ; another planet's transit or a gap's edge?)) |
| 9.650737 d | 67.15 | 1.29 | 5.189 | 129 | alias (one transit deviates (epoch 99, 6.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-79 b, Kepler-79 c, Kepler-79 d, Kepler-79 e subtracted; 1,899,891 points over 5594.7 d, white noise 1087 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.86031 d | 173.5 | 3.3 | 6.429 | 14 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 9, 8.2σ; another planet's transit or a gap's edge?)) |
| 62.99214 d | 111 | 4.8 | 6.427 | 22 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 14, 8.2σ; another planet's transit or a gap's edge?)) |
| 88.47168 d | 115.4 | 5.93 | 6.416 | 18 | candidate (inconsistent depths: χ²/dof 4.3) |
| 93.42083 d | 99.25 | 6.72 | 6.166 | 16 | alias |
| 68.51273 d | 72.98 | 8.49 | 6.047 | 24 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 14, 7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

