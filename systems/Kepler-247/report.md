# Kepler-247

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158792051 | 4 | 2 min | 67,823 | 2460313 to 2460559 |
| Kepler | kplr007434875 | 37 | 29 min, 59 s | 1,289,825 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 20.13 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-247 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 380 | folded (SNR 34.6) | — | 0.01976 +0.00058 −0.00059 | 88.81 +0.74 −0.68 | 0.239 +0.125 −0.148 | 11.45 +0.33 −0.40 | 2.194 +0.061 −0.045 | 391 +23 −23 | ok, 125 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455688.92026 ± 0.00193, P 3.3361247 ± 0.0000154 d, 360 ppm in the fold.

Kepler fit: 125 of 375 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.423 +0.256 −0.231 g/cm³, every a/R★ from it): Rp/R★ 0.01861 +0.00142 −0.00130, i 89.01 +0.69 −1.00°, b 0.193 +0.193 −0.134, a/R★ 11.25 +0.38 −0.37.

**Velocities:** no velocities.

![Kepler-247 b folded, Kepler](figures/Kepler-247_b_kepler_fold.svg)

## Kepler-247 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| Kepler | 135 | 134 | 2.85 | 0.05063 +0.00057 −0.00059 | 88.87 +0.19 −0.16 | 0.455 +0.050 −0.067 | 23.13 +0.72 −0.69 | 2.955 +0.015 −0.014 | 2563 +58 −59 | ok, 134 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 93 windows (the model integrates over the longer exposure).

**All missions on one line:** 134 times over 3.9 yr; T0 2455803.100663 ± 0.000185, P 9.43946097 ± 4.4e-6 d; χ²ᵣ 1.306, scatter 4.301 min (median error 2.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): 153.9 ± 715 ms/yr (ΔBIC 4.837).

![O − C of Kepler-247 c](figures/Kepler-247_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.423 +0.256 −0.231 g/cm³, every a/R★ from it): Rp/R★ 0.04997 +0.00082 −0.00099, i 88.79 +0.22 −0.18°, b 0.473 +0.055 −0.072, a/R★ 22.51 +0.77 −0.74.

**Velocities:** no velocities.

![Kepler-247 c folded, Kepler](figures/Kepler-247_c_kepler_fold.svg)

## Kepler-247 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | part by part | — | 0.05027 +0.00079 −0.00082 | 88.95 +0.08 −0.07 | 0.685 +0.025 −0.031 | 37.45 +1.37 −1.13 | 3.325 +0.034 −0.035 | 2527 +80 −82 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2454991.15794 ± null, P 20.4835146 ± 0.00098 d, 1350 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 40 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.423 +0.256 −0.231 g/cm³, every a/R★ from it): Rp/R★ 0.05042 +0.00078 −0.00083, i 88.95 +0.08 −0.08°, b 0.690 +0.028 −0.032, a/R★ 37.74 +1.29 −1.24.

**Velocities:** no velocities.

![Kepler-247 d folded, Kepler](figures/Kepler-247_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-247 b, Kepler-247 c, Kepler-247 d subtracted; 67,452 points over 246.344 d, white noise 21840 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.73464 d | 15830 | 1.05 | 6.291 | 3 | alias |
| 25.03842 d | 12830 | 1.15 | 6.231 | 4 | candidate |
| 11.20077 d | 7661 | 0.92 | 5.246 | 10 | candidate |
| 3.116691 d | 5490 | 0.484 | 4.778 | 30 | alias |
| 0.5262067 d | 1746 | 0.792 | 4.739 | 181 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-247 b, Kepler-247 c, Kepler-247 d subtracted; 1,271,408 points over 1450.04 d, white noise 1678 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Listed: 71.75495 d (619.1 ppm, SNR 14.42, 16 transits); 92.17334 d (702.1 ppm, SNR 13.76, 12 transits); 76.7946 d (593.5 ppm, SNR 13.37, 13 transits); 4.094667 d (142.7 ppm, SNR 12.35, 304 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.48197 d | 390.3 | 6.01 | 26.9 | 57 | residue (inconsistent depths: χ²/dof 14.3; odd/even transits offset by 31.1 min (4.5σ): an eccentric eclipsing binary at 40.9639 d?) |
| 40.96536 d | 421 | 6.15 | 21.37 | 30 | residue (inconsistent depths: χ²/dof 14.5; secondary eclipse at phase 0.499, 76% of the transit's depth (SNR 15.3): a companion that bright is a star (eclipsing binary)) |
| 61.43266 d | 609.9 | 4.15 | 20.68 | 23 | residue (inconsistent depths: χ²/dof 22.0; secondary eclipse at phase 0.666, 92% of the transit's depth (SNR 17.1): a companion that bright is a star (eclipsing binary)) |
| 10.23838 d | 245.4 | 4.56 | 20.59 | 118 | residue (inconsistent depths: χ²/dof 13.5; odd/even depths differ by 17.4σ; odd/even depths differ by 17.4σ (43 and 456 ppm): an eclipsing binary at 20.4768 d?) |
| 81.8969 d | 785.6 | 2.91 | 17.26 | 14 | residue (inconsistent depths: χ²/dof 21.3; secondary eclipse at phase 0.250, 70% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-247 b, Kepler-247 c, Kepler-247 d subtracted; 1,354,147 points over 5594.69 d, white noise 1722 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.8248 d | 1043 | 0.902 | 13.44 | 12 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 89.1; odd/even depths differ by 3.7σ) |
| 60.69293 d | 455.1 | 1.84 | 9.902 | 23 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 30.7; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (143 and 755 ppm): an eclipsing binary at 121.3859 d?) |
| 36.41186 d | 433.1 | 1.31 | 9.842 | 31 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 32.8; odd/even depths differ by 9.3σ; odd/even depths differ by 7.7σ (126 and 800 ppm): an eclipsing binary at 72.8237 d?) |
| 40.20198 d | 475.3 | 1.15 | 9.379 | 25 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 18.7; odd/even depths differ by 3.0σ) |
| 53.85307 d | 456.7 | 1.37 | 9.029 | 25 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 24.7) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

