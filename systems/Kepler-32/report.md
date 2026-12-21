# Kepler-32

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273590427 | 7 | 2 min | 124,646 | 2459420 to 2460559 |
| Kepler | kplr009787239 | 29 | 29 min, 59 s | 899,956 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 38.63 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 11.83 mmag (an upper bound).

## Kepler-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 49.1) | — | 0.03573 +0.00072 −0.00079 | 89.00 +0.55 −0.38 | 0.350 +0.109 −0.186 | 19.96 +0.89 −0.99 | 2.205 +0.032 −0.031 | 1276 +52 −56 | ok, 177 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 198 transits folded at one period: T0 2455694.85673 ± 0.00192, P 5.9012804 ± 0.0000268 d, 1270 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 100 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.440 +0.536 −0.496 g/cm³, every a/R★ from it): Rp/R★ 0.03414 +0.00125 −0.00128, i 89.19 +0.47 −0.43°, b 0.287 +0.138 −0.166, a/R★ 20.14 +0.78 −0.78.

**Velocities:** no velocities.

![Kepler-32 b folded, Kepler](figures/Kepler-32_b_kepler_fold.svg)

## Kepler-32 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 34.3) | — | 0.03256 +0.00083 −0.00090 | 88.95 +0.31 −0.24 | 0.474 +0.081 −0.128 | 25.91 +1.45 −1.34 | 2.366 +0.065 −0.048 | 1060 +54 −58 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 134 transits folded at one period: T0 2455695.05280 ± 0.00207, P 8.7520736 ± 0.000043 d, 1000 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 72 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.440 +0.536 −0.496 g/cm³, every a/R★ from it): Rp/R★ 0.03232 +0.00142 −0.00129, i 89.25 +0.49 −0.40°, b 0.344 +0.171 −0.221, a/R★ 26.20 +1.01 −1.01.

**Velocities:** no velocities.

![Kepler-32 c folded, Kepler](figures/Kepler-32_c_kepler_fold.svg)

## Kepler-32 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 41 | 7.89 | 0.04238 +0.00069 −0.00076 | 89.44 +0.13 −0.11 | 0.480 +0.068 −0.094 | 49.24 +2.52 −2.24 | 3.268 +0.049 −0.047 | 1796 +59 −64 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**All missions on one line:** 41 times over 4.0 yr; T0 2455717.187373 ± 0.000816, P 22.78078446 ± 4.8e-5 d; χ²ᵣ 1.212, scatter 13.49 min (median error 7.89 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4152 ± 7320 ms/yr (ΔBIC 3.323).

![O − C of Kepler-32 d](figures/Kepler-32_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.440 +0.536 −0.496 g/cm³, every a/R★ from it): Rp/R★ 0.04145 +0.00122 −0.00121, i 89.42 +0.10 −0.10°, b 0.502 +0.066 −0.076, a/R★ 49.57 +1.92 −1.92.

**Velocities:** no velocities.

![Kepler-32 d folded, Kepler](figures/Kepler-32_d_kepler_fold.svg)

## Kepler-32 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| Kepler | 368 | folded (SNR 17.5) | — | 0.01867 +0.00089 −0.00096 | 88.61 +0.88 −0.79 | 0.302 +0.160 −0.189 | 12.33 +0.57 −0.58 | 1.730 +0.075 −0.079 | 349 +34 −35 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 401 transits folded at one period: T0 2455693.51132 ± 0.00147, P 2.8959924 ± 0.0000101 d, 361 ppm in the fold.

Kepler fit: 185 of 369 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.440 +0.536 −0.496 g/cm³, every a/R★ from it): Rp/R★ 0.01697 +0.00287 −0.00322, i 88.46 +1.06 −1.38°, b 0.334 +0.302 −0.229, a/R★ 12.53 +0.48 −0.49.

**Velocities:** no velocities.

![Kepler-32 e folded, Kepler](figures/Kepler-32_e_kepler_fold.svg)

## Kepler-32 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 234 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 1424 | folded (SNR 15.1) | — | 0.01393 +0.00102 −0.00103 | 86.51 +2.35 −2.64 | 0.305 +0.216 −0.206 | 4.95 +0.24 −0.23 | 1.103 +0.070 −0.091 | 194 +30 −28 | ok, 339 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1545 transits folded at one period: T0 2455694.37750 ± 0.000999, P 0.7429601 ± 0.00000176 d, 190 ppm in the fold.

Kepler fit: 339 of 1355 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.440 +0.536 −0.496 g/cm³, every a/R★ from it): Rp/R★ 0.01598 +0.00452 −0.00521, i 82.56 +4.22 −3.69°, b 0.661 +0.299 −0.371, a/R★ 5.06 +0.20 −0.20.

**Velocities:** no velocities.

![Kepler-32 f folded, Kepler](figures/Kepler-32_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-32 b, Kepler-32 c, Kepler-32 d, Kepler-32 e, Kepler-32 f subtracted; 124,110 points over 1139.21 d, white noise 41880 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.49988 d | 16980 | 3.92 | 6.813 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 54.06789 d | 16580 | 3.34 | 6.715 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 71.03072 d | 17090 | 3.63 | 6.692 | 3 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.2σ (17706 and -1097 ppm): an eclipsing binary at 142.0614 d?) |
| 5.875242 d | 12310 | 0.566 | 6.389 | 31 | residue |
| 2.56051 d | 7775 | 0.47 | 5.439 | 67 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-32 b, Kepler-32 c, Kepler-32 d, Kepler-32 e, Kepler-32 f subtracted; 897,812 points over 1459.46 d, white noise 3058 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.64931 d | 3403 | 3.86 | 44.21 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 113.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.2σ; odd/even depths differ by 33.2σ (5470 and 249 ppm): an eclipsing binary at 153.2986 d?) |
| 97.64398 d | 3085 | 4.18 | 42.35 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 115.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 52.5σ; odd/even depths differ by 52.9σ (7918 and 55 ppm): an eclipsing binary at 195.2880 d?) |
| 80.18343 d | 3002 | 3.92 | 41.44 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 114.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.6σ; odd/even depths differ by 36.1σ (5494 and 266 ppm): an eclipsing binary at 160.3669 d?) |
| 91.13928 d | 2621 | 4.09 | 40.43 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 117.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.4σ; odd/even depths differ by 29.2σ (4158 and 273 ppm): an eclipsing binary at 182.2786 d?) |
| 96.17095 d | 2804 | 4.16 | 40.39 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 116.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 50.3σ; odd/even depths differ by 50.5σ (7555 and 230 ppm): an eclipsing binary at 192.3419 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-32 b, Kepler-32 c, Kepler-32 d, Kepler-32 e, Kepler-32 f subtracted; 1,022,374 points over 5594.7 d, white noise 3118 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.6493 d | 3297 | 4.19 | 46.01 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 118.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.4σ; odd/even depths differ by 34.4σ (5294 and 254 ppm): an eclipsing binary at 153.2986 d?) |
| 80.18608 d | 3023 | 3.92 | 42.78 | 12 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 119.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.5σ; odd/even depths differ by 37.2σ (5495 and 262 ppm): an eclipsing binary at 160.3722 d?) |
| 91.13928 d | 2662 | 4.09 | 42.04 | 16 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 121.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.2σ; odd/even depths differ by 30.1σ (4195 and 282 ppm): an eclipsing binary at 182.2786 d?) |
| 98.62187 d | 2827 | 3.87 | 40.58 | 12 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 119.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.7σ; odd/even depths differ by 62.2σ (9520 and 56 ppm): an eclipsing binary at 197.2437 d?) |
| 81.17365 d | 2732 | 3.93 | 40.3 | 14 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 120.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.3σ; odd/even depths differ by 41.2σ (5563 and 19 ppm): an eclipsing binary at 162.3473 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

