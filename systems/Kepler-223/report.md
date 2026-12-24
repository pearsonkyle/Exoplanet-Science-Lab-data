# Kepler-223

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273876171 | 4 | 2 min | 68,237 | 2460313 to 2460559 |
| Kepler | kplr010227020 | 25 | 29 min, 59 s | 801,937 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 36.53 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 6.759 d in 2 of 12 seasons (not reliable), rms beyond its errors 6.147 mmag (an upper bound).

## Kepler-223 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 14.5) | — | 0.01443 +0.00117 −0.00114 | 86.90 +1.45 −1.00 | 0.530 +0.138 −0.237 | 9.79 +0.65 −0.61 | 4.979 +0.425 −0.481 | 208 +35 −32 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455694.14852 ± 0.00419, P 7.3844516 ± 0.0000735 d, 226 ppm in the fold.

Kepler fit: 42 of 124 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.050 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.01460 +0.00394 −0.00377, i 86.21 +2.20 −1.87°, b 0.623 +0.295 −0.358, a/R★ 9.33 +0.52 −0.45.

**Velocities:** no velocities.

![Kepler-223 b folded, Kepler](figures/Kepler-223_b_kepler_fold.svg)

## Kepler-223 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 15.3) | — | 0.01758 +0.00112 −0.00122 | 87.09 +1.01 −0.70 | 0.604 +0.108 −0.196 | 11.85 +0.76 −0.75 | 5.186 +0.621 −0.442 | 309 +41 −41 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455690.29185 ± 0.00424, P 9.8481052 ± 0.0000992 d, 278 ppm in the fold.

Kepler fit: 46 of 92 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.050 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.01968 +0.00269 −0.00249, i 87.25 +1.44 −1.12°, b 0.545 +0.207 −0.284, a/R★ 11.31 +0.64 −0.55.

**Velocities:** no velocities.

![Kepler-223 c folded, Kepler](figures/Kepler-223_c_kepler_fold.svg)

## Kepler-223 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 27.1) | — | 0.02316 +0.00083 −0.00077 | 88.76 +0.77 −0.68 | 0.335 +0.153 −0.202 | 15.52 +0.76 −0.94 | 7.037 +0.235 −0.341 | 536 +39 −35 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455690.01647 ± 0.00569, P 14.7872378 ± 0.0002 d, 507 ppm in the fold.

Kepler fit: 32 of 64 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.050 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.02184 +0.00141 −0.00154, i 89.24 +0.53 −0.65°, b 0.197 +0.165 −0.138, a/R★ 14.83 +0.83 −0.72.

**Velocities:** no velocities.

![Kepler-223 d folded, Kepler](figures/Kepler-223_d_kepler_fold.svg)

## Kepler-223 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 17.3) | — | 0.02019 +0.00077 −0.00077 | 88.23 +0.41 −0.38 | 0.581 +0.081 −0.106 | 18.81 +1.29 −1.23 | 6.711 +0.243 −0.208 | 408 +32 −31 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455697.85618 ± 0.0057, P 19.7237244 ± 0.000267 d, 375 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.050 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.02240 +0.00179 −0.00185, i 87.57 +0.30 −0.26°, b 0.762 +0.056 −0.072, a/R★ 17.97 +1.01 −0.87.

**Velocities:** no velocities.

![Kepler-223 e folded, Kepler](figures/Kepler-223_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-223 b, Kepler-223 c, Kepler-223 d, Kepler-223 e subtracted; 67,871 points over 246.344 d, white noise 39410 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.78329 d | 19450 | 1.86 | 5.706 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 7.849352 d | 11160 | 1.36 | 5.657 | 13 | alias |
| 2.968263 d | 6133 | 1.71 | 5.466 | 32 | alias |
| 2.392756 d | 3051 | 5.38 | 5.446 | 42 | candidate |
| 1.545837 d | 4030 | 2.09 | 5.351 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-223 b, Kepler-223 c, Kepler-223 d, Kepler-223 e subtracted; 799,936 points over 1459.46 d, white noise 2389 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.16431 d | 537.2 | 2.85 | 7.319 | 10 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 13.3σ; another planet's transit or a gap's edge?)) |
| 58.1278 d | 417.9 | 2.87 | 6.837 | 14 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 13.4σ; another planet's transit or a gap's edge?)) |
| 57.14449 d | 433.7 | 2.27 | 6.358 | 14 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 13.9σ; another planet's transit or a gap's edge?)) |
| 91.95237 d | 565.7 | 2.02 | 6.252 | 9 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 12.9σ; another planet's transit or a gap's edge?)) |
| 78.09109 d | 405.7 | 2.96 | 6.159 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 13, 13.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-223 b, Kepler-223 c, Kepler-223 d, Kepler-223 e subtracted; 868,157 points over 5594.7 d, white noise 2540 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.16991 d | 698.3 | 1.81 | 7.571 | 10 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, 11.9σ; another planet's transit or a gap's edge?)) |
| 58.12774 d | 411.3 | 2.91 | 6.807 | 16 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, 13.2σ; another planet's transit or a gap's edge?)) |
| 89.87295 d | 459.9 | 2.86 | 6.49 | 12 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 11, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ) |
| 91.9508 d | 521.9 | 2.37 | 6.293 | 10 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 11, 13.4σ; another planet's transit or a gap's edge?)) |
| 78.09529 d | 393.4 | 3.21 | 6.256 | 13 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 13, 13.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

