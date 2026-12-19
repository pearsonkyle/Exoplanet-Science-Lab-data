# Kepler-27

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137556626 | 4 | 2 min | 72,903 | 2460313 to 2460559 |
| Kepler | kplr005792202 | 37 | 29 min, 59 s | 1,289,829 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 53.96 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.75 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 5.288 mmag (an upper bound).

## Kepler-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | 80 | 6.11 | 0.05156 +0.00160 −0.00144 | 89.02 +0.52 −0.41 | 0.514 +0.134 −0.245 | 29.79 +3.60 −3.26 | 3.610 +0.061 −0.062 | 2658 +167 −147 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 55 windows (the model integrates over the longer exposure).

**All missions on one line:** 80 times over 3.9 yr; T0 2455804.437678 ± 0.001100, P 15.33527756 ± 4.1e-5 d; χ²ᵣ 5.997, scatter 17.19 min (median error 6.11 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 711.38 d, half-amplitude 18.7 ± 1.03 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.26e-13.

![O − C of Kepler-27 b](figures/Kepler-27_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.375 +0.555 −0.564 g/cm³, every a/R★ from it): Rp/R★ 0.05001 +0.00130 −0.00115, i 89.13 +0.32 −0.34°, b 0.470 +0.126 −0.151, a/R★ 30.91 +2.24 −2.67.

**Velocities:** no velocities.

![Kepler-27 b folded, Kepler](figures/Kepler-27_b_kepler_fold.svg)

## Kepler-27 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 4.41 | 0.06675 +0.00143 −0.00165 | 89.24 +0.20 −0.16 | 0.590 +0.074 −0.118 | 44.24 +3.64 −3.23 | 4.815 +0.067 −0.057 | 4456 +194 −217 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**All missions on one line:** 43 times over 3.9 yr; T0 2455769.692308 ± 0.001650, P 31.33063050 ± 1.2e-4 d; χ²ᵣ 11.48, scatter 15.39 min (median error 4.41 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 731.81 d, half-amplitude 17.82 ± 1.08 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000312.

![O − C of Kepler-27 c](figures/Kepler-27_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.375 +0.555 −0.564 g/cm³, every a/R★ from it): Rp/R★ 0.06427 +0.00154 −0.00132, i 89.54 +0.26 −0.23°, b 0.399 +0.152 −0.213, a/R★ 49.77 +3.61 −4.31.

**Velocities:** no velocities.

![Kepler-27 c folded, Kepler](figures/Kepler-27_c_kepler_fold.svg)

## Kepler-27 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 195 | folded (SNR 24.4) | — | 0.02350 +0.00101 −0.00092 | 89.07 +0.62 −0.92 | 0.275 +0.218 −0.182 | 16.64 +1.06 −1.41 | 2.938 +0.115 −0.153 | 552 +49 −43 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 210 transits folded at one period: T0 2455693.49419 ± 0.00253, P 6.5462858 ± 0.0000393 d, 499 ppm in the fold.

Kepler fit: 65 of 195 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.375 +0.555 −0.564 g/cm³, every a/R★ from it): Rp/R★ 0.02348 +0.00233 −0.00278, i 88.47 +0.83 −0.69°, b 0.467 +0.181 −0.244, a/R★ 17.52 +1.27 −1.52.

**Velocities:** no velocities.

![Kepler-27 d folded, Kepler](figures/Kepler-27_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-27 b, Kepler-27 c, Kepler-27 d subtracted; 72,525 points over 246.344 d, white noise 57650 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.714953 d | 7526 | 0.806 | 6.755 | 142 | candidate |
| 55.67036 d | 53010 | 1.1 | 6.687 | 2 | unstable (single event: one transit carries 68% of the SNR²) |
| 3.776308 d | 22390 | 0.409 | 6.479 | 29 | candidate |
| 3.050896 d | 8797 | 1.67 | 5.49 | 33 | alias |
| 3.572273 d | 15550 | 0.61 | 5.299 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-27 b, Kepler-27 c, Kepler-27 d subtracted; 1,286,748 points over 1459.46 d, white noise 2988 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.94847 d | 525.4 | 3.06 | 7.126 | 15 | residue |
| 58.89993 d | 294.6 | 5.79 | 7.097 | 22 | unstable (inconsistent depths: χ²/dof 5.3) |
| 45.77785 d | 292.7 | 4.13 | 6.578 | 29 | alias (inconsistent depths: χ²/dof 3.5) |
| 3.147325 d | 128.5 | 1.31 | 5.794 | 362 | alias |
| 4.727782 d | 213.1 | 0.692 | 5.705 | 185 | unstable (one transit deviates (epoch 203, 11.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-27 b, Kepler-27 c, Kepler-27 d subtracted; 1,359,833 points over 5594.69 d, white noise 3007 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.94765 d | 481.7 | 3.75 | 7.519 | 17 | residue |
| 76.89851 d | 670.2 | 1.9 | 7.452 | 18 | candidate (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 11.9) |
| 99.36233 d | 997.2 | 1.12 | 7.193 | 10 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 9, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.7σ (1696 and 393 ppm): an eclipsing binary at 198.7247 d?) |
| 87.58564 d | 1005 | 0.961 | 7.17 | 10 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 10, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ) |
| 75.52757 d | 770.5 | 1.31 | 7.125 | 14 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 12, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ (318 and 1094 ppm): an eclipsing binary at 151.0551 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

