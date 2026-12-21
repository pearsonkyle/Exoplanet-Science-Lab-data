# Kepler-286

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290035455 | 3 | 2 min | 46,642 | 2460480 to 2460559 |
| Kepler | kplr010858691 | 27 | 29 min, 59 s | 803,078 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 33.85 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-286 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 664 | folded (SNR 19.4) | — | 0.01270 +0.00074 −0.00079 | 87.03 +1.97 −2.59 | 0.330 +0.227 −0.212 | 6.26 +0.64 −0.62 | 2.053 +0.159 −0.136 | 161 +19 −19 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 709 transits folded at one period: T0 2455693.84770 ± 0.00171, P 1.7963212 ± 0.00000731 d, 181 ppm in the fold.

Kepler fit: 165 of 660 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.523 +0.855 −0.535 g/cm³, every a/R★ from it): Rp/R★ 0.01183 +0.00283 −0.00302, i 85.98 +2.70 −3.56°, b 0.444 +0.397 −0.294, a/R★ 6.38 +1.02 −0.86.

**Velocities:** no velocities.

![Kepler-286 b folded, Kepler](figures/Kepler-286_b_kepler_fold.svg)

## Kepler-286 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 347 | folded (SNR 15.6) | — | 0.01343 +0.00076 −0.00072 | 87.87 +1.41 −1.64 | 0.385 +0.219 −0.247 | 10.26 +0.95 −1.26 | 2.392 +0.142 −0.134 | 180 +21 −19 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 369 transits folded at one period: T0 2455693.83690 ± 0.00195, P 3.4680879 ± 0.000016 d, 189 ppm in the fold.

Kepler fit: 173 of 346 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.523 +0.855 −0.535 g/cm³, every a/R★ from it): Rp/R★ 0.01419 +0.00266 −0.00259, i 87.20 +1.82 −1.82°, b 0.491 +0.292 −0.317, a/R★ 9.89 +1.58 −1.33.

**Velocities:** no velocities.

![Kepler-286 c folded, Kepler](figures/Kepler-286_c_kepler_fold.svg)

## Kepler-286 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | folded (SNR 12.3) | — | 0.01361 +0.00092 −0.00080 | 88.73 +0.90 −1.22 | 0.303 +0.251 −0.212 | 13.66 +1.40 −1.37 | 3.122 +0.255 −0.287 | 185 +26 −21 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 218 transits folded at one period: T0 2455693.94586 ± 0.00255, P 5.9143079 ± 0.0000358 d, 169 ppm in the fold.

Kepler fit: 100 of 200 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.523 +0.855 −0.535 g/cm³, every a/R★ from it): Rp/R★ 0.01263 +0.00263 −0.00306, i 87.87 +1.39 −1.43°, b 0.530 +0.298 −0.338, a/R★ 14.12 +2.26 −1.90.

**Velocities:** no velocities.

![Kepler-286 d folded, Kepler](figures/Kepler-286_d_kepler_fold.svg)

## Kepler-286 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 10.3) | — | 0.01796 +0.00119 −0.00108 | 89.24 +0.45 −0.39 | 0.617 +0.145 −0.316 | 46.36 +8.83 −8.15 | 3.918 +0.158 −0.169 | 323 +44 −38 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455702.86902 ± 0.00396, P 29.2214662 ± 0.000275 d, 273 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.523 +0.855 −0.535 g/cm³, every a/R★ from it): Rp/R★ 0.01931 +0.00170 −0.00188, i 88.98 +0.35 −0.30°, b 0.737 +0.093 −0.180, a/R★ 40.97 +6.56 −5.51.

**Velocities:** no velocities.

![Kepler-286 e folded, Kepler](figures/Kepler-286_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-286 b, Kepler-286 c, Kepler-286 d, Kepler-286 e subtracted; 46,381 points over 79.3182 d, white noise 36280 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.21. Listed: 12.89152 d (57650 ppm, SNR 9.179, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.96144 d | 121500 | 0.48 | 10.85 | 1 |  (1 transit with data) |
| 24.35598 d | 90290 | 0.495 | 10.43 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?)) |
| 12.89152 d | 57650 | 0.581 | 9.179 | 3 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 4, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 4.6σ (26721 and 86296 ppm): an eclipsing binary at 25.7830 d?) |
| 19.46145 d | 52730 | 0.507 | 8.323 | 3 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (118495 and 20899 ppm): an eclipsing binary at 38.9229 d?) |
| 10.31341 d | 31130 | 0.543 | 7.68 | 7 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (17641 and 48772 ppm): an eclipsing binary at 20.6268 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-286 b, Kepler-286 c, Kepler-286 d, Kepler-286 e subtracted; 801,208 points over 1459.45 d, white noise 466.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.4683 d | 63.39 | 2.33 | 5.362 | 347 | residue (inconsistent depths: χ²/dof 1.3) |
| 0.6811318 d | 52.94 | 0.538 | 4.734 | 782 | alias |
| 1.061149 d | 59.17 | 0.672 | 4.72 | 498 | alias (one transit deviates (epoch 880, -14.0σ; another planet's transit or a gap's edge?)) |
| 1.00536 d | 75.44 | 0.388 | 4.675 | 523 | candidate |
| 1.525363 d | 45.56 | 1.52 | 4.601 | 757 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-286 b, Kepler-286 c, Kepler-286 d, Kepler-286 e subtracted; 847,898 points over 5594.69 d, white noise 2163 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.34363 d | 409.5 | 1.5 | 5.832 | 17 | candidate (single event: one transit carries 54% of the SNR²) |
| 37.40914 d | 211 | 2.37 | 5.467 | 34 | candidate |
| 13.87327 d | 110.8 | 2.9 | 5.227 | 92 | residue (inconsistent depths: χ²/dof 1.6) |
| 18.7462 d | 242.3 | 0.661 | 4.551 | 32 | candidate |
| 12.89382 d | 232 | 0.494 | 4.516 | 46 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

