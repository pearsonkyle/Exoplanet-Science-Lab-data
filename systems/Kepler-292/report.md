# Kepler-292

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006962977 | 25 | 29 min, 59 s | 674,627 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-292 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 438 | folded (SNR 13.9) | — | 0.01495 +0.00070 −0.00075 | 88.74 +0.81 −1.05 | 0.202 +0.160 −0.132 | 9.09 +0.38 −0.34 | 2.134 +0.088 −0.089 | 223 +21 −22 | ok, 219 windows |

Kepler: too shallow to time transit by transit; all 470 transits folded at one period: T0 2455714.28673 ± 0.00186, P 2.5808376 ± 0.0000117 d, 209 ppm in the fold.

Kepler fit: 219 of 437 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.029 +0.218 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.01647 +0.00230 −0.00260, i 88.20 +1.24 −1.73°, b 0.282 +0.264 −0.194, a/R★ 8.94 +0.31 −0.30.

**Velocities:** no velocities.

![Kepler-292 b folded, Kepler](figures/Kepler-292_b_kepler_fold.svg)

## Kepler-292 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 304 | folded (SNR 16.3) | — | 0.01648 +0.00072 −0.00069 | 89.23 +0.53 −0.76 | 0.154 +0.144 −0.105 | 11.32 +0.41 −0.35 | 2.502 +0.080 −0.094 | 271 +24 −22 | ok, 151 windows |

Kepler: too shallow to time transit by transit; all 328 transits folded at one period: T0 2455712.43526 ± 0.00216, P 3.7154678 ± 0.0000196 d, 273 ppm in the fold.

Kepler fit: 151 of 301 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.029 +0.218 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.01681 +0.00246 −0.00272, i 88.09 +1.26 −1.57°, b 0.378 +0.314 −0.249, a/R★ 11.40 +0.39 −0.38.

**Velocities:** no velocities.

![Kepler-292 c folded, Kepler](figures/Kepler-292_c_kepler_fold.svg)

## Kepler-292 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 155 | folded (SNR 25.6) | — | 0.02373 +0.00081 −0.00069 | 89.40 +0.41 −0.50 | 0.184 +0.146 −0.125 | 17.55 +0.65 −0.61 | 3.061 +0.102 −0.096 | 563 +39 −32 | ok, 78 windows |

Kepler: too shallow to time transit by transit; all 175 transits folded at one period: T0 2455713.42319 ± 0.00266, P 7.0556658 ± 0.0000457 d, 539 ppm in the fold.

Kepler fit: 78 of 155 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.029 +0.218 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.02530 +0.00196 −0.00201, i 88.80 +0.74 −0.57°, b 0.368 +0.170 −0.224, a/R★ 17.48 +0.60 −0.58.

**Velocities:** no velocities.

![Kepler-292 d folded, Kepler](figures/Kepler-292_d_kepler_fold.svg)

## Kepler-292 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 93 | folded (SNR 21.7) | — | 0.02303 +0.00061 −0.00061 | 89.63 +0.27 −0.33 | 0.164 +0.139 −0.118 | 25.05 +0.88 −0.82 | 3.659 +0.112 −0.117 | 530 +29 −28 | ok, 93 windows |

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455718.72160 ± 0.00305, P 11.9787778 ± 0.000089 d, 556 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.029 +0.218 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.02527 +0.00134 −0.00122, i 89.45 +0.37 −0.39°, b 0.242 +0.163 −0.162, a/R★ 24.88 +0.86 −0.83.

**Velocities:** no velocities.

![Kepler-292 e folded, Kepler](figures/Kepler-292_e_kepler_fold.svg)

## Kepler-292 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 53 | folded (SNR 18.3) | — | 0.02395 +0.00075 −0.00080 | 89.59 +0.27 −0.25 | 0.264 +0.151 −0.176 | 37.27 +1.55 −1.52 | 4.185 +0.148 −0.120 | 574 +36 −37 | ok, 53 windows |

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455706.55912 ± 0.00347, P 20.8341938 ± 0.000176 d, 580 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.029 +0.218 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.02416 +0.00116 −0.00107, i 89.66 +0.22 −0.25°, b 0.217 +0.151 −0.141, a/R★ 35.98 +1.24 −1.20.

**Velocities:** no velocities.

![Kepler-292 f folded, Kepler](figures/Kepler-292_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-292 b, Kepler-292 c, Kepler-292 d, Kepler-292 e, Kepler-292 f subtracted; 672,866 points over 1421.2 d, white noise 615.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.27037 d | 1099 | 0.514 | 7.792 | 8 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 4.2σ (1729 and 518 ppm): an eclipsing binary at 110.5407 d?) |
| 40.04271 d | 306.2 | 3.18 | 6.503 | 30 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 35, 7.5σ; another planet's transit or a gap's edge?)) |
| 5.546994 d | 298.5 | 0.488 | 6.378 | 77 | alias |
| 1.49442 d | 192.4 | 0.25 | 5.805 | 295 | alias |
| 43.86049 d | 408.8 | 1.64 | 5.73 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

