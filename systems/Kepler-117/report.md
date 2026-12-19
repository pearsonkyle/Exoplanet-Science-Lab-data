# Kepler-117

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299032847 | 5 | 2 min | 79,563 | 2460313 to 2460559 |
| Kepler | kplr010723750 | 43 | 29 min, 59 s | 1,666,018 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 12.55 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 18.76 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-117 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 64 | 2.75 | 0.04623 +0.00035 −0.00033 | 88.52 +0.17 −0.16 | 0.509 +0.040 −0.044 | 18.84 +0.53 −0.52 | 7.309 +0.026 −0.024 | 2137 +32 −30 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 58 windows (the model integrates over the longer exposure).

**All missions on one line:** 64 times over 3.9 yr; T0 2455730.658533 ± 0.000786, P 18.79592992 ± 3.8e-5 d; χ²ᵣ 10.64, scatter 9.015 min (median error 2.75 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 50.647 d, half-amplitude 8.094 ± 0.497 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000239 (near the sampling: an alias is possible).

![O − C of Kepler-117 b](figures/Kepler-117_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.355 +0.025 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.04632 +0.00029 −0.00029, i 88.63 +0.16 −0.15°, b 0.449 +0.038 −0.044, a/R★ 18.78 +0.43 −0.39.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 38580 m/s, mass < 761.4 M Jup (95%), e held. The catalogue: K 6.5 m/s, 0.094 M Jup, e 0.0493.

![Kepler-117 b folded, Kepler](figures/Kepler-117_b_kepler_fold.svg)

## Kepler-117 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.01) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | 27 | 1.32 | 0.07016 +0.00032 −0.00031 | 89.53 +0.08 −0.07 | 0.317 +0.044 −0.049 | 37.42 +0.56 −0.59 | 10.882 +0.023 −0.025 | 4922 +46 −43 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.01; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 27 times over 3.9 yr; T0 2455730.488015 ± 0.000237, P 50.79033551 ± 3.0e-5 d; χ²ᵣ 1.785, scatter 1.746 min (median error 1.32 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7341 ± 4750 ms/yr (ΔBIC -0.9665).

![O − C of Kepler-117 c](figures/Kepler-117_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.355 +0.025 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.06989 +0.00039 −0.00041, i 89.50 +0.13 −0.10°, b 0.316 +0.057 −0.077, a/R★ 36.44 +0.83 −0.76.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 21170 m/s, mass < 528.2 M Jup (95%), e held. The catalogue: K 90.4 m/s, 1.84 M Jup, e 0.0323.

![Kepler-117 c folded, Kepler](figures/Kepler-117_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-117 b, Kepler-117 c subtracted; 79,086 points over 246.343 d, white noise 12590 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.231357 d | 723.4 | 4.35 | 5.839 | 93 | candidate |
| 3.830463 d | 2066 | 2.05 | 5.824 | 25 | candidate |
| 13.29851 d | 5280 | 0.912 | 5.532 | 7 | candidate |
| 15.86298 d | 4315 | 1.91 | 5.481 | 5 | candidate |
| 12.78484 d | 6420 | 0.682 | 5.435 | 7 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-117 b, Kepler-117 c subtracted; 1,661,434 points over 1459.46 d, white noise 1055 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Listed: 85.20074 d (290.6 ppm, SNR 9.454, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20074 d | 290.6 | 1.99 | 9.454 | 16 | threshold (inconsistent depths: χ²/dof 16.9) |
| 81.5478 d | 158 | 4.05 | 7.136 | 15 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 9.5) |
| 32.66029 d | 112 | 2.98 | 6.92 | 38 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 10.1σ; another planet's transit or a gap's edge?)) |
| 46.76793 d | 138.1 | 2.53 | 6.572 | 28 | residue (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 10, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (59 and 227 ppm): an eclipsing binary at 93.5359 d?) |
| 21.30022 d | 113.5 | 1.65 | 6.564 | 60 | alias (inconsistent depths: χ²/dof 5.2; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (166 and 60 ppm): an eclipsing binary at 42.6004 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-117 b, Kepler-117 c subtracted; 1,740,520 points over 5594.69 d, white noise 1100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.02. Listed: 85.20126 d (280.9 ppm, SNR 9.595, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20126 d | 280.9 | 2.16 | 9.595 | 17 | threshold (inconsistent depths: χ²/dof 16.0) |
| 42.6016 d | 162.2 | 1.92 | 7.485 | 34 | unstable (inconsistent depths: χ²/dof 9.6; odd/even depths differ by 5.7σ; odd/even depths differ by 5.5σ (51 and 288 ppm): an eclipsing binary at 85.2032 d?) |
| 81.54756 d | 159 | 4.05 | 7.22 | 16 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 9.0) |
| 82.46655 d | 173.9 | 3.31 | 7.064 | 16 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 11.1; odd/even depths differ by 5.5σ; odd/even depths differ by 5.0σ (325 and 76 ppm): an eclipsing binary at 164.9331 d?) |
| 32.66021 d | 113.5 | 2.88 | 6.937 | 42 | unstable (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 10.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

