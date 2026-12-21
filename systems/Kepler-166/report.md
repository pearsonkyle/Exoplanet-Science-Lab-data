# Kepler-166

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26814955 | 4 | 2 min | 67,364 | 2460313 to 2460559 |
| Kepler | kplr011192998 | 27 | 29 min, 59 s | 784,298 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 15.98 ppt. ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-166 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | 137 | 6.99 | 0.02918 +0.00044 −0.00045 | 88.72 +0.31 −0.24 | 0.446 +0.065 −0.094 | 19.93 +0.87 −0.76 | 2.722 +0.024 −0.022 | 852 +26 −26 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler fit: 69 of 137 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 137 times over 4.0 yr; T0 2455731.745710 ± 0.000373, P 7.65025030 ± 7.4e-6 d; χ²ᵣ 0.9742, scatter 7.707 min (median error 6.99 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1307 ± 1150 ms/yr (ΔBIC 3.638).

![O − C of Kepler-166 b](figures/Kepler-166_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.523 +0.217 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.02867 +0.00070 −0.00067, i 88.72 +0.22 −0.23°, b 0.443 +0.064 −0.069, a/R★ 19.84 +0.55 −0.67.

**Velocities:** no velocities.

![Kepler-166 b folded, Kepler](figures/Kepler-166_b_kepler_fold.svg)

## Kepler-166 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.07) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 32 | 7.45 | 0.02968 +0.00048 −0.00047 | 89.70 +0.17 −0.14 | 0.279 +0.117 −0.158 | 54.05 +1.65 −2.17 | 4.798 +0.050 −0.049 | 881 +28 −28 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.07; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 32 times over 3.9 yr; T0 2455769.947327 ± 0.001540, P 34.25955981 ± 1.4e-4 d; χ²ᵣ 3.794, scatter 13.58 min (median error 7.45 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -108700 ± 22500 ms/yr (ΔBIC -85.32).

![O − C of Kepler-166 c](figures/Kepler-166_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.523 +0.217 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.02990 +0.00057 −0.00054, i 89.73 +0.17 −0.13°, b 0.254 +0.109 −0.160, a/R★ 53.90 +1.50 −1.83.

**Velocities:** no velocities.

![Kepler-166 c folded, Kepler](figures/Kepler-166_c_kepler_fold.svg)

## Kepler-166 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 760 | folded (SNR 59.5) | — | 0.01876 +0.00040 −0.00040 | 88.53 +0.98 −1.10 | 0.172 +0.122 −0.115 | 6.76 +0.16 −0.19 | 1.761 +0.035 −0.032 | 352 +15 −15 | ok, 190 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 824 transits folded at one period: T0 2455694.36204 ± 0.00154, P 1.5540063 ± 0.00000567 d, 355 ppm in the fold.

Kepler fit: 190 of 760 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.523 +0.217 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.02035 +0.00075 −0.00079, i 88.50 +0.97 −1.24°, b 0.178 +0.146 −0.115, a/R★ 6.85 +0.19 −0.23.

**Velocities:** no velocities.

![Kepler-166 d folded, Kepler](figures/Kepler-166_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-166 b, Kepler-166 c, Kepler-166 d subtracted; 66,984 points over 246.343 d, white noise 16160 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.220436 d | 3637 | 0.681 | 5.969 | 43 | candidate |
| 0.8159098 d | 2745 | 0.402 | 5.636 | 114 | candidate |
| 0.6376483 d | 2343 | 0.403 | 5.413 | 144 | candidate |
| 2.692235 d | 4191 | 0.546 | 5.36 | 33 | candidate |
| 0.5005686 d | 1478 | 0.775 | 5.359 | 186 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-166 b, Kepler-166 c, Kepler-166 d subtracted; 782,328 points over 1459.45 d, white noise 273.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.78036 d | 449.6 | 1.11 | 7.73 | 7 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 6, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.4σ (193 and 703 ppm): an eclipsing binary at 161.5607 d?) |
| 96.05578 d | 317.6 | 1.95 | 7.452 | 12 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 8.8σ; another planet's transit or a gap's edge?)) |
| 66.82537 d | 180.1 | 3.91 | 7.385 | 17 | threshold |
| 37.69853 d | 289.3 | 0.924 | 7.224 | 14 | unstable (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 13, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 26.9267 d | 189.1 | 1.45 | 7.088 | 41 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 19, 10.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-166 b, Kepler-166 c, Kepler-166 d subtracted; 849,582 points over 5594.69 d, white noise 278.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.78062 d | 455.7 | 1.09 | 7.773 | 8 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 6, 9.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (195 and 702 ppm): an eclipsing binary at 161.5612 d?) |
| 66.82503 d | 181.3 | 3.91 | 7.432 | 19 | alias |
| 96.05739 d | 336.1 | 1.8 | 7.29 | 12 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 5, 8.4σ; another planet's transit or a gap's edge?)) |
| 37.69879 d | 244.3 | 1.21 | 7.281 | 27 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 13, 11.3σ; another planet's transit or a gap's edge?)) |
| 26.92671 d | 192.2 | 1.44 | 7.122 | 45 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 19, 10.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

