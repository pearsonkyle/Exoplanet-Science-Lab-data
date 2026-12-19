# Kepler-23

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27083727 | 13 | 30 min, 10 min, 3 min, 2 min | 124,670 | 2458683 to 2460584 |
| Kepler | kplr011512246 | 46 | 29 min, 59 s | 1,787,475 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 5.215 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.937 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 6.839 mmag (an upper bound).

## Kepler-23 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 22.3) | — | 0.00947 +0.00073 −0.00059 | 87.55 +1.38 −0.99 | 0.436 +0.174 −0.241 | 10.20 +0.45 −0.41 | 4.833 +0.398 −0.493 | 90 +14 −11 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455689.12427 ± 0.00447, P 7.1069775 ± 0.0000748 d, 83.5 ppm in the fold.

Kepler fit: 36 of 180 windows fitted (one in 5), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.393 +0.038 −0.040 g/cm³, every a/R★ from it): Rp/R★ 0.01070 +0.00107 −0.00119, i 88.29 +1.14 −1.20°, b 0.305 +0.200 −0.201, a/R★ 10.16 +0.32 −0.35.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 9264 m/s, mass < 98.63 M Jup (95%), e held.

![Kepler-23 b folded, Kepler](figures/Kepler-23_b_kepler_fold.svg)

## Kepler-23 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 4.15) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | 113 | 12.6 | 0.01817 +0.00028 −0.00027 | 89.15 +0.58 −0.61 | 0.199 +0.131 −0.135 | 13.39 +0.27 −0.47 | 6.119 +0.053 −0.056 | 330 +10 −10 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.15; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 109 windows (the model integrates over the longer exposure).

Kepler fit: 38 of 113 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 113 times over 4.0 yr; T0 2455718.257153 ± 0.001320, P 10.74243827 ± 3.6e-5 d; χ²ᵣ 2.964, scatter 21.81 min (median error 12.6 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 475.35 d, half-amplitude 22.62 ± 1.52 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.01e-24.

![O − C of Kepler-23 c](figures/Kepler-23_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.393 +0.038 −0.040 g/cm³, every a/R★ from it): Rp/R★ 0.01875 +0.00058 −0.00056, i 89.01 +0.64 −0.65°, b 0.232 +0.141 −0.146, a/R★ 13.38 +0.42 −0.47.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 6828 m/s, mass < 82.06 M Jup (95%), e held.

![Kepler-23 c folded, Kepler](figures/Kepler-23_c_kepler_fold.svg)

## Kepler-23 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 31.4) | — | 0.01365 +0.00040 −0.00038 | 88.36 +0.37 −0.32 | 0.488 +0.072 −0.096 | 17.07 +0.80 −0.74 | 6.054 +0.115 −0.088 | 186 +11 −10 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455683.20478 ± 0.0054, P 15.2743807 ± 0.000194 d, 158 ppm in the fold.

Kepler fit: 29 of 85 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.393 +0.038 −0.040 g/cm³, every a/R★ from it): Rp/R★ 0.01436 +0.00086 −0.00080, i 88.77 +0.72 −0.52°, b 0.361 +0.147 −0.206, a/R★ 16.92 +0.53 −0.59.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 6426 m/s, mass < 87.4 M Jup (95%), e held.

![Kepler-23 d folded, Kepler](figures/Kepler-23_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-23 b, Kepler-23 c, Kepler-23 d subtracted; 123,989 points over 1900.97 d, white noise 4979 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Listed: 74.12443 d (54780 ppm, SNR 54.22, 2 transits); 81.62611 d (34010 ppm, SNR 46.54, 3 transits); 84.71615 d (28240 ppm, SNR 38.03, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.12443 d | 54780 | 4.3 | 54.22 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 22, 31.1σ; another planet's transit or a gap's edge?)) |
| 81.62611 d | 34010 | 5.06 | 46.54 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 2572.3; odd/even depths differ by 34.2σ; odd/even depths differ by 37.9σ (791 and 52476 ppm): an eclipsing binary at 163.2522 d?) |
| 84.71615 d | 28240 | 3.96 | 38.03 | 3 | threshold (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 1433.0; odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (23968 and 30359 ppm): an eclipsing binary at 169.4323 d?; odd/even transits offset by 24.7 min (3.4σ): an eccentric eclipsing binary at 169.4323 d?) |
| 54.41602 d | 22270 | 4.29 | 35.08 | 4 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 1950.2; odd/even depths differ by 45.2σ; odd/even depths differ by 43.1σ (-667 and 57478 ppm): an eclipsing binary at 108.8320 d?) |
| 27.0075 d | 5671 | 3.9 | 16.41 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 62, 59.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.4σ (1732 and 7836 ppm): an eclipsing binary at 54.0150 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-23 b, Kepler-23 c, Kepler-23 d subtracted; 1,782,484 points over 1470.43 d, white noise 739.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.79044 d | 84.09 | 8.45 | 7.887 | 13 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (133 and 41 ppm): an eclipsing binary at 197.5809 d?) |
| 97.09145 d | 77.84 | 8.4 | 7.16 | 12 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (155 and 26 ppm): an eclipsing binary at 194.1829 d?) |
| 85.52527 d | 66.56 | 8.76 | 7.016 | 15 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 5, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.0σ (113 and 37 ppm): an eclipsing binary at 171.0505 d?) |
| 99.36482 d | 84.72 | 6.9 | 6.991 | 12 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 10.8) |
| 73.85386 d | 59.33 | 9.83 | 6.844 | 16 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 6, 12.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-23 b, Kepler-23 c, Kepler-23 d subtracted; 1,907,400 points over 5630.8 d, white noise 760 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.14582 d | 119.9 | 0.909 | 5.195 | 33 | candidate |
| 49.77349 d | 44.83 | 6.21 | 4.98 | 32 | residue (inconsistent depths: χ²/dof 2.7) |
| 49.19766 d | 62.89 | 3.09 | 4.839 | 33 | alias |
| 54.3504 d | 30.31 | 12.4 | 4.683 | 30 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 9, 11.9σ; another planet's transit or a gap's edge?)) |
| 28.89298 d | 29.98 | 6.09 | 4.234 | 53 | alias (one transit deviates (epoch 187, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

