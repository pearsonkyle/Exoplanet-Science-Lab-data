# Kepler-487

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139158696 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005972334 | 28 | 29 min, 59 s | 1,008,496 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 27.95 ppt. ZTF g: 11.16 d in 1 of 9 seasons (not reliable), rms beyond its errors 8.933 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 11.59 mmag (an upper bound).

## Kepler-487 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 9.56) | — | 0.13660 +0.00908 −0.00925 | 88.86 +0.33 −0.24 | 0.577 +0.094 −0.146 | 28.91 +1.64 −1.56 | 3.994 +0.194 −0.205 | 18658 +2562 −2443 | ok, 4 windows |
| Kepler | 59 | 59 | 0.67 | 0.11432 +0.00044 −0.00050 | 88.81 +0.03 −0.03 | 0.563 +0.011 −0.012 | 27.07 +0.22 −0.21 | 4.169 +0.010 −0.010 | 13069 +101 −114 | ok, 59 windows |

TESS: too shallow to time transit by transit; all 4 transits folded at one period: T0 2460525.26601 ± 0.0037, P 15.3587677 ± 0.00374 d, 17300 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 43 windows (the model integrates over the longer exposure).

**All missions on one line:** 59 times over 3.7 yr; T0 2455625.812152 ± 0.000075, P 15.35876850 ± 3.3e-6 d; χ²ᵣ 1.386, scatter 0.8321 min (median error 0.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): -362.9 ± 591 ms/yr (ΔBIC 3.555).

![O − C of Kepler-487 b](figures/Kepler-487_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.653 +0.072 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.11426 +0.00069 −0.00072, i 88.86 +0.06 −0.06°, b 0.547 +0.020 −0.022, a/R★ 27.42 +0.39 −0.37.

**Velocities:** no velocities.

**Long baseline:** 60 times over 15.18 yr (Kepler 59, TESS 1): dP/dt 6.132 ± 356 ms/yr (ΔBIC 4.094). No flag.

![All published times of Kepler-487 b](figures/Kepler-487_b_baseline.svg)

![Kepler-487 b folded, TESS](figures/Kepler-487_b_tess_fold.svg)

![Kepler-487 b folded, Kepler](figures/Kepler-487_b_kepler_fold.svg)

## Kepler-487 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.08) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 17.4) | — | 0.01963 +0.00063 −0.00061 | 89.73 +0.19 −0.18 | 0.251 +0.146 −0.170 | 53.25 +1.91 −2.35 | 5.445 +0.143 −0.126 | 385 +25 −24 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455692.76960 ± 0.00408, P 38.6510522 ± 0.000374 d, 420 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.653 +0.072 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.02020 +0.00094 −0.00094, i 89.63 +0.18 −0.14°, b 0.323 +0.123 −0.158, a/R★ 50.73 +0.72 −0.68.

**Velocities:** no velocities.

![Kepler-487 c folded, Kepler](figures/Kepler-487_c_kepler_fold.svg)

## Kepler-487 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 366 | folded (SNR 57.3) | — | 0.02336 +0.00057 −0.00060 | 87.22 +1.17 −0.89 | 0.410 +0.104 −0.160 | 8.48 +0.45 −0.47 | 2.048 +0.040 −0.039 | 546 +27 −28 | ok, 122 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 404 transits folded at one period: T0 2455693.44672 ± 0.0018, P 2.4184079 ± 0.0000103 d, 571 ppm in the fold.

Kepler fit: 122 of 366 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.653 +0.072 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.02342 +0.00128 −0.00124, i 86.31 +0.72 −0.60°, b 0.516 +0.080 −0.100, a/R★ 8.00 +0.11 −0.11.

**Velocities:** no velocities.

![Kepler-487 d folded, Kepler](figures/Kepler-487_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-487 b, Kepler-487 c, Kepler-487 d subtracted; 36,395 points over 52.6539 d, white noise 31940 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.339334 d | 11730 | 0.266 | 5.519 | 37 | candidate |
| 15.22864 d | 17460 | 1.43 | 5.452 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 0.6696884 d | 7959 | 0.278 | 5.378 | 73 | candidate |
| 5.765588 d | 18720 | 0.399 | 5.316 | 9 | candidate |
| 0.7426763 d | 9469 | 0.2 | 5.23 | 68 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-487 b, Kepler-487 c, Kepler-487 d subtracted; 1,005,938 points over 1459.46 d, white noise 1700 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Listed: 0.7086201 d (153.8 ppm, SNR 26.09, 1249 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7086201 d | 153.8 | 1.61 | 26.09 | 1249 | threshold |
| 1.417242 d | 160.7 | 1.46 | 18.41 | 623 | alias (secondary eclipse at phase 0.493, 96% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |
| 2.125871 d | 169.1 | 1.54 | 16.25 | 419 | alias (secondary eclipse at phase 0.337, 88% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 2.834478 d | 178.5 | 1.37 | 14.02 | 298 | alias (secondary eclipse at phase 0.251, 94% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |
| 3.543127 d | 182 | 1.54 | 13.46 | 245 | alias (secondary eclipse at phase 0.603, 81% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-487 b, Kepler-487 c, Kepler-487 d subtracted; 1,042,779 points over 5594.69 d, white noise 1704 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Listed: 0.7086195 d (155 ppm, SNR 26.25, 1320 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7086195 d | 155 | 1.61 | 26.25 | 1320 | threshold |
| 1.417237 d | 162.6 | 1.46 | 18.61 | 658 | alias (secondary eclipse at phase 0.494, 96% of the transit's depth (SNR 17.7): a companion that bright is a star (eclipsing binary)) |
| 2.12587 d | 169.9 | 1.54 | 16.3 | 441 | alias (secondary eclipse at phase 0.337, 85% of the transit's depth (SNR 13.8): a companion that bright is a star (eclipsing binary)) |
| 2.834468 d | 172.9 | 1.49 | 14.21 | 334 | alias (secondary eclipse at phase 0.253, 89% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |
| 3.543127 d | 177.9 | 1.68 | 13.7 | 258 | alias (secondary eclipse at phase 0.200, 84% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

