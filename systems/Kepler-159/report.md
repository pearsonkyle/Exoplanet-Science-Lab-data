# Kepler-159

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169082553 | 3 | 2 min | 55,151 | 2460313 to 2460559 |
| Kepler | kplr005640085 | 30 | 29 min, 59 s | 1,053,565 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 24.59 ppt. ZTF g: 20.96 d in 1 of 9 seasons (not reliable), rms beyond its errors 9.184 mmag (an upper bound). ZTF r: 11.61 d in 2 of 9 seasons, rms beyond its errors 0 mmag (an upper bound). Rotation period: **11.61 d** (ZTF r).

## Kepler-159 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.57) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 51.7) | — | 0.03146 +0.00048 −0.00048 | 88.68 +0.13 −0.15 | 0.576 +0.043 −0.043 | 25.07 +0.80 −0.89 | 2.643 +0.031 −0.029 | 990 +30 −30 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 119 transits folded at one period: T0 2455690.80379 ± 0.00228, P 10.1396237 ± 0.0000548 d, 900 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 69 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.954 +0.330 −0.333 g/cm³, every a/R★ from it): Rp/R★ 0.02975 +0.00074 −0.00071, i 88.90 +0.20 −0.18°, b 0.482 +0.060 −0.075, a/R★ 25.23 +0.91 −0.98.

**Velocities:** no velocities.

![Kepler-159 b folded, Kepler](figures/Kepler-159_b_kepler_fold.svg)

## Kepler-159 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 26 | 25 | 6.84 | 0.04078 +0.00085 −0.00092 | 89.69 +0.13 −0.09 | 0.354 +0.083 −0.141 | 66.40 +2.51 −2.51 | 4.920 +0.056 −0.069 | 1663 +70 −74 | ok, 25 windows |

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: Short cadence binned to 300 s in 16 windows (the model integrates over the longer exposure).

**All missions on one line:** 25 times over 3.9 yr; T0 2455681.354168 ± 0.021200, P 43.58270791 ± 2.1e-3 d; χ²ᵣ 468.7, scatter 134.1 min (median error 6.84 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 43599 d, half-amplitude 829500 ± 35200 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.03e-11 (near the sampling: an alias is possible).

![O − C of Kepler-159 c](figures/Kepler-159_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.954 +0.330 −0.333 g/cm³, every a/R★ from it): Rp/R★ 0.04075 +0.00087 −0.00079, i 89.71 +0.12 −0.10°, b 0.341 +0.096 −0.131, a/R★ 66.69 +2.40 −2.60.

**Velocities:** no velocities.

![Kepler-159 c folded, Kepler](figures/Kepler-159_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-159 b, Kepler-159 c subtracted; 54,908 points over 246.345 d, white noise 23210 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.873395 d | 9565 | 0.982 | 5.664 | 10 | candidate |
| 1.410912 d | 5527 | 0.51 | 5.631 | 55 | candidate |
| 4.852194 d | 8681 | 0.646 | 5.27 | 15 | candidate |
| 2.40741 d | 3919 | 1.36 | 5.101 | 33 | alias |
| 2.61651 d | 5853 | 0.703 | 5.082 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-159 b, Kepler-159 c subtracted; 1,050,483 points over 1459.46 d, white noise 1660 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.14277 d | 203.6 | 9.04 | 8.707 | 14 | residue (inconsistent depths: χ²/dof 4.9) |
| 58.28286 d | 196.1 | 6.18 | 7.825 | 19 | threshold (inconsistent depths: χ²/dof 6.0; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (299 and 106 ppm): an eclipsing binary at 116.5657 d?) |
| 92.34627 d | 248.8 | 6.9 | 7.603 | 11 | candidate (inconsistent depths: χ²/dof 9.7) |
| 14.78052 d | 204.4 | 1.61 | 7.464 | 69 | threshold (one transit deviates (epoch 34, 6.2σ; another planet's transit or a gap's edge?)) |
| 16.4663 d | 124.3 | 3.58 | 6.941 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-159 b, Kepler-159 c subtracted; 1,105,848 points over 5594.7 d, white noise 1664 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.14229 d | 206.2 | 9.04 | 8.826 | 14 | residue (inconsistent depths: χ²/dof 5.0) |
| 58.28831 d | 183.9 | 6.72 | 7.794 | 20 | alias (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (280 and 104 ppm): an eclipsing binary at 116.5766 d?) |
| 91.07502 d | 351 | 4.58 | 7.728 | 9 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 1, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (562 and 236 ppm): an eclipsing binary at 182.1500 d?) |
| 14.78052 d | 206.9 | 1.59 | 7.548 | 73 | threshold (one transit deviates (epoch 34, 6.0σ; another planet's transit or a gap's edge?)) |
| 49.30438 d | 213.3 | 4.05 | 7.21 | 24 | alias (inconsistent depths: χ²/dof 4.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

