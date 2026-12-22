# Kepler-29

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273875635 | 5 | 2 min | 86,612 | 2460313 to 2460559 |
| Kepler | kplr010358759 | 23 | 29 min, 59 s | 652,395 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 31.21 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 9.511 d in 2 of 5 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-29 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 34.5) | — | 0.02841 +0.00070 −0.00071 | 88.89 +0.28 −0.25 | 0.450 +0.078 −0.101 | 23.23 +1.01 −1.04 | 3.144 +0.068 −0.058 | 807 +40 −40 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455696.12343 ± 0.00243, P 10.3393647 ± 0.0000596 d, 847 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 45 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.009 +0.285 −0.203 g/cm³, every a/R★ from it): Rp/R★ 0.02768 +0.00099 −0.00113, i 88.79 +0.40 −0.25°, b 0.472 +0.091 −0.150, a/R★ 22.47 +1.02 −0.78.

**Velocities:** no velocities.

![Kepler-29 b folded, Kepler](figures/Kepler-29_b_kepler_fold.svg)

## Kepler-29 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 24.1) | — | 0.02400 +0.00068 −0.00065 | 89.62 +0.26 −0.37 | 0.181 +0.169 −0.125 | 27.00 +0.98 −1.15 | 3.748 +0.141 −0.133 | 576 +33 −31 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455696.03835 ± 0.00271, P 13.2866147 ± 0.0000854 d, 650 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.009 +0.285 −0.203 g/cm³, every a/R★ from it): Rp/R★ 0.02332 +0.00086 −0.00078, i 89.64 +0.25 −0.33°, b 0.167 +0.152 −0.114, a/R★ 26.57 +1.20 −0.93.

**Velocities:** no velocities.

![Kepler-29 c folded, Kepler](figures/Kepler-29_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-29 b, Kepler-29 c subtracted; 86,173 points over 246.344 d, white noise 32130 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.52351 d | 23450 | 3.23 | 7.747 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 14.10146 d | 8907 | 2.54 | 6.744 | 9 | unstable (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 6.8) |
| 24.4704 d | 11600 | 3.09 | 6.51 | 4 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (6497 and 18166 ppm): an eclipsing binary at 48.9408 d?) |
| 25.68006 d | 12680 | 2.53 | 6.373 | 4 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 3.9σ; another planet's transit or a gap's edge?)) |
| 7.038132 d | 5035 | 3.57 | 6.298 | 17 | candidate (one transit deviates (epoch 9, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-29 b, Kepler-29 c subtracted; 650,696 points over 1459.46 d, white noise 583.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.29083 d | 209.7 | 2.71 | 7.248 | 69 | residue (inconsistent depths: χ²/dof 2.1) |
| 26.58398 d | 300.6 | 2.17 | 6.515 | 33 | residue |
| 6.645846 d | 125.4 | 2.78 | 6.197 | 135 | residue (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 4.6σ; odd/even depths differ by 3.8σ (63 and 217 ppm): an eclipsing binary at 13.2917 d?) |
| 5.600333 d | 268.8 | 0.461 | 5.95 | 78 | alias |
| 20.66961 d | 208.3 | 2.17 | 5.236 | 45 | residue (one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-29 b, Kepler-29 c subtracted; 737,171 points over 5594.7 d, white noise 2370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.29087 d | 211.7 | 2.71 | 7.32 | 79 | residue (inconsistent depths: χ²/dof 2.0) |
| 26.58076 d | 385.6 | 1.18 | 6.164 | 31 | residue |
| 20.66951 d | 204.1 | 2.17 | 5.129 | 52 | residue (inconsistent depths: χ²/dof 2.0) |
| 14.09524 d | 197.6 | 1.45 | 4.859 | 70 | unstable |
| 54.12362 d | 408.4 | 1.27 | 4.634 | 15 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

