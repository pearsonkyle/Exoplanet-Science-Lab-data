# Kepler-210

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63283780 | 9 | 30 min, 2 min | 149,113 | 2458711 to 2460559 |
| Kepler | kplr007447200 | 36 | 29 min, 59 s | 1,243,021 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 5.922 d in 1 of 8 sectors (not reliable); 5-95 % range 9.333 ppt. ZTF g: 12.36 d in 1 of 9 seasons (not reliable), rms beyond its errors 9.46 mmag (an upper bound). ZTF r: 12.12 d in 2 of 10 seasons, rms beyond its errors 4.375 mmag (an upper bound). Rotation period: **12.12 d** (ZTF r).

## Kepler-210 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | folded (SNR 11.9) | — | 0.04050 +0.00188 −0.00201 | 86.95 +0.49 −0.43 | 0.550 +0.063 −0.079 | 10.34 +0.35 −0.34 | 1.606 +0.059 −0.058 | 1641 +156 −159 | ok, 91 windows |
| Kepler | 498 | 491 | 2.04 | 0.03827 +0.00044 −0.00046 | 87.26 +0.43 −0.38 | 0.489 +0.049 −0.063 | 10.23 +0.37 −0.33 | 1.682 +0.010 −0.009 | 1465 +34 −35 | ok, 123 windows |

TESS: too shallow to time transit by transit; all 103 transits folded at one period: T0 2459635.59884 ± 0.00135, P 2.4532472 ± 0.0000062 d, 1610 ppm in the fold.

Kepler fit: 123 of 491 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 491 times over 4.0 yr; T0 2455830.632524 ± 0.000060, P 2.45323628 ± 4.0e-7 d; χ²ᵣ 1.086, scatter 2.588 min (median error 2.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): 57.55 ± 61.7 ms/yr (ΔBIC 5.251).

![O − C of Kepler-210 b](figures/Kepler-210_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.225 +0.086 −0.148 g/cm³, every a/R★ from it): Rp/R★ 0.03846 +0.00042 −0.00040, i 87.19 +0.14 −0.18°, b 0.496 +0.025 −0.023, a/R★ 10.09 +0.09 −0.16.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 3819 m/s, mass < 21.55 M Jup (95%), e held.

![Kepler-210 b folded, TESS](figures/Kepler-210_b_tess_fold.svg)

![Kepler-210 b folded, Kepler](figures/Kepler-210_b_kepler_fold.svg)

## Kepler-210 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | folded (SNR 13.9) | — | 0.05170 +0.00232 −0.00185 | 89.29 +0.43 −0.38 | 0.283 +0.142 −0.170 | 22.65 +0.71 −0.71 | 2.712 +0.096 −0.112 | 2673 +245 −188 | ok, 31 windows |
| Kepler | 153 | 153 | 1.47 | 0.05053 +0.00031 −0.00024 | 89.65 +0.22 −0.26 | 0.134 +0.097 −0.086 | 22.12 +0.17 −0.38 | 2.870 +0.009 −0.008 | 2553 +32 −24 | ok, 153 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459636.60961 ± 0.00222, P 7.9725814 ± 0.0000331 d, 2670 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 106 windows (the model integrates over the longer exposure).

**All missions on one line:** 153 times over 4.0 yr; T0 2455841.698321 ± 0.000111, P 7.97251444 ± 2.4e-6 d; χ²ᵣ 1.985, scatter 3.114 min (median error 1.47 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 734.31 d, half-amplitude 1.919 ± 0.173 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 9.47e-13.

![O − C of Kepler-210 c](figures/Kepler-210_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.225 +0.086 −0.148 g/cm³, every a/R★ from it): Rp/R★ 0.05059 +0.00036 −0.00031, i 89.67 +0.21 −0.25°, b 0.127 +0.094 −0.080, a/R★ 22.13 +0.20 −0.34.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 3601 m/s, mass < 30.19 M Jup (95%), e held.

![Kepler-210 c folded, TESS](figures/Kepler-210_c_tess_fold.svg)

![Kepler-210 c folded, Kepler](figures/Kepler-210_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-210 b, Kepler-210 c subtracted; 148,556 points over 1847.82 d, white noise 7335 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.2764 d | 4761 | 1.15 | 6.62 | 4 | alias |
| 84.65416 d | 6290 | 1.25 | 6.562 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 81.41664 d | 3130 | 3.44 | 6.426 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 70.82004 d | 4867 | 2.26 | 6.326 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 88.52504 d | 4866 | 2.26 | 6.317 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-210 b, Kepler-210 c subtracted; 1,239,649 points over 1459.46 d, white noise 843.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.26635 d | 239.6 | 5.37 | 28.83 | 102 | residue (inconsistent depths: χ²/dof 8.4; secondary eclipse at phase 0.374, 66% of the transit's depth (SNR 19.2): a companion that bright is a star (eclipsing binary)) |
| 24.53311 d | 261.7 | 5.42 | 22.01 | 50 | alias (inconsistent depths: χ²/dof 9.2; secondary eclipse at phase 0.499, 77% of the transit's depth (SNR 17.5): a companion that bright is a star (eclipsing binary)) |
| 6.13314 d | 117.1 | 5.98 | 21.02 | 202 | residue (inconsistent depths: χ²/dof 7.1; odd/even depths differ by 19.6σ; odd/even depths differ by 18.7σ (19 and 227 ppm): an eclipsing binary at 12.2663 d?; secondary eclipse at phase 0.751, 78% of the transit's depth (SNR 16.2): a companion that bright is a star (eclipsing binary)) |
| 1.115404 d | 46.76 | 6.65 | 20.78 | 1106 | residue (inconsistent depths: χ²/dof 2.9) |
| 2.045369 d | 51.69 | 8.13 | 18.7 | 604 | residue (inconsistent depths: χ²/dof 3.2; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (40 and 63 ppm): an eclipsing binary at 4.0907 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-210 b, Kepler-210 c subtracted; 1,388,819 points over 5594.69 d, white noise 856.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.2664 d | 247.1 | 5.05 | 30.71 | 122 | threshold (inconsistent depths: χ²/dof 8.0; secondary eclipse at phase 0.375, 67% of the transit's depth (SNR 20.5): a companion that bright is a star (eclipsing binary)) |
| 24.53324 d | 262.4 | 5.42 | 23.5 | 60 | alias (inconsistent depths: χ²/dof 8.9; secondary eclipse at phase 0.499, 77% of the transit's depth (SNR 18.6): a companion that bright is a star (eclipsing binary)) |
| 6.133248 d | 137.7 | 4.01 | 21.66 | 237 | alias (inconsistent depths: χ²/dof 6.1; odd/even depths differ by 20.7σ; odd/even depths differ by 19.7σ (19 and 270 ppm): an eclipsing binary at 12.2665 d?; secondary eclipse at phase 0.749, 72% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 49.06536 d | 290.6 | 5.56 | 18.48 | 29 | alias (inconsistent depths: χ²/dof 6.9; odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (351 and 232 ppm): an eclipsing binary at 98.1307 d?; secondary eclipse at phase 0.750, 80% of the transit's depth (SNR 15.4): a companion that bright is a star (eclipsing binary)) |
| 36.80006 d | 255.9 | 5.05 | 17.95 | 41 | alias (inconsistent depths: χ²/dof 7.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (337 and 188 ppm): an eclipsing binary at 73.6001 d?; secondary eclipse at phase 0.667, 95% of the transit's depth (SNR 17.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

