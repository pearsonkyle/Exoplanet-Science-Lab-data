# Kepler-210

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63283780 | 9 | 30 min, 2 min | 149,113 | 2458711 to 2460559 |
| Kepler | kplr007447200 | 36 | 29 min, 59 s | 1,243,021 | 2454965 to 2456424 |

## Kepler-210 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | folded (SNR 11.9) | — | 0.04066 +0.00175 −0.00194 | 87.01 +0.53 −0.44 | 0.539 +0.064 −0.083 | 10.34 +0.39 −0.34 | 1.614 +0.059 −0.060 | 1653 +146 −154 | ok, 81 windows |
| Kepler | 498 | 491 | 2.04 | 0.03827 +0.00044 −0.00046 | 87.26 +0.43 −0.38 | 0.489 +0.049 −0.063 | 10.23 +0.37 −0.33 | 1.682 +0.010 −0.009 | 1465 +34 −35 | ok, 123 windows |

TESS: too shallow to time transit by transit; all 103 transits folded at one period: T0 2459635.59884 ± 0.00134, P 2.4532472 ± 0.00000617 d, 1610 ppm in the fold.

Kepler fit: 123 of 491 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 491 times over 4.0 yr; T0 2455830.632524 ± 0.000060, P 2.45323628 ± 4.0e-7 d; χ²ᵣ 1.086, scatter 2.588 min (median error 2.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): 57.55 ± 61.7 ms/yr (ΔBIC 5.251).

![O − C of Kepler-210 b](figures/Kepler-210_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-210 b folded, TESS](figures/Kepler-210_b_tess_fold.svg)

![Kepler-210 b folded, Kepler](figures/Kepler-210_b_kepler_fold.svg)

## Kepler-210 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | folded (SNR 14.3) | — | 0.05173 +0.00206 −0.00197 | 89.33 +0.42 −0.41 | 0.266 +0.156 −0.163 | 22.64 +0.67 −0.68 | 2.725 +0.085 −0.118 | 2676 +218 −200 | ok, 31 windows |
| Kepler | 153 | 153 | 1.47 | 0.05053 +0.00031 −0.00024 | 89.65 +0.22 −0.26 | 0.134 +0.097 −0.086 | 22.12 +0.17 −0.38 | 2.870 +0.009 −0.008 | 2553 +32 −24 | ok, 153 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459636.60961 ± 0.00216, P 7.9725895 ± 0.0000323 d, 2710 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 106 windows (the model integrates over the longer exposure).

**All missions on one line:** 153 times over 4.0 yr; T0 2455841.698321 ± 0.000111, P 7.97251444 ± 2.4e-6 d; χ²ᵣ 1.985, scatter 3.114 min (median error 1.47 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 734.31 d, half-amplitude 1.919 ± 0.173 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 9.47e-13.

![O − C of Kepler-210 c](figures/Kepler-210_c_oc.svg)

**Velocities:** no useful velocities.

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

**Kepler:** Kepler-210 b, Kepler-210 c subtracted; 1,239,649 points over 1459.46 d, white noise 843.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Listed: 0.6811906 d (30.04 ppm, SNR 17.13, 1813 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.26635 d | 239.6 | 5.37 | 28.83 | 102 | residue (inconsistent depths: χ²/dof 8.4; secondary eclipse at phase 0.374, 66% of the transit's depth (SNR 19.2): a companion that bright is a star (eclipsing binary)) |
| 24.53311 d | 261.7 | 5.42 | 22.01 | 50 | alias (inconsistent depths: χ²/dof 9.2; secondary eclipse at phase 0.499, 77% of the transit's depth (SNR 17.5): a companion that bright is a star (eclipsing binary)) |
| 6.13314 d | 117.1 | 5.98 | 21.02 | 202 | residue (inconsistent depths: χ²/dof 7.1; odd/even depths differ by 19.6σ; odd/even depths differ by 18.7σ (19 and 227 ppm): an eclipsing binary at 12.2663 d?; secondary eclipse at phase 0.751, 78% of the transit's depth (SNR 16.2): a companion that bright is a star (eclipsing binary)) |
| 1.115404 d | 46.76 | 6.65 | 20.78 | 1106 | residue (inconsistent depths: χ²/dof 2.9) |
| 2.045369 d | 51.69 | 8.13 | 18.7 | 604 | residue (inconsistent depths: χ²/dof 3.2; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (40 and 63 ppm): an eclipsing binary at 4.0907 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

