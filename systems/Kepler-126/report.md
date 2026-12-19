# Kepler-126

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159046962 | 8 | 30 min, 2 min | 128,615 | 2458683 to 2460533 |
| Kepler | kplr008292840 | 42 | 29 min, 59 s | 1,546,308 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 1.057 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-126 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.34) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | 111 | 9.89 | 0.01006 +0.00017 −0.00019 | 88.65 +0.47 −0.33 | 0.370 +0.076 −0.119 | 15.71 +0.54 −0.53 | 4.792 +0.096 −0.054 | 101 +3 −4 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.34; 7.1 and above the same search at other phases are needed).

Kepler fit: 37 of 111 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 111 times over 3.9 yr; T0 2455782.471464 ± 0.000818, P 10.49569210 ± 2.4e-5 d; χ²ᵣ 2.284, scatter 17.12 min (median error 9.89 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4546 ± 4080 ms/yr (ΔBIC 1.871).

![O − C of Kepler-126 b](figures/Kepler-126_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.685 +0.034 −0.057 g/cm³, every a/R★ from it): Rp/R★ 0.01037 +0.00033 −0.00033, i 88.90 +0.40 −0.39°, b 0.306 +0.097 −0.111, a/R★ 15.86 +0.26 −0.45.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 565.6 m/s, mass < 6.543 M Jup (95%), e held. The catalogue: K 0.0523 m/s, 0.0129436 M Jup, e 0.07.

![Kepler-126 b folded, Kepler](figures/Kepler-126_b_kepler_fold.svg)

## Kepler-126 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 51 | 8.79 | 0.01082 +0.00011 −0.00011 | 88.62 +0.13 −0.12 | 0.611 +0.032 −0.040 | 25.37 +0.88 −0.79 | 5.303 +0.032 −0.031 | 117 +2 −2 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 42 windows (the model integrates over the longer exposure).

**All missions on one line:** 51 times over 3.8 yr; T0 2455738.735559 ± 0.001110, P 21.86971628 ± 6.5e-5 d; χ²ᵣ 2.039, scatter 29.9 min (median error 8.79 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2557 ± 11600 ms/yr (ΔBIC 3.832).

![O − C of Kepler-126 c](figures/Kepler-126_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.685 +0.034 −0.057 g/cm³, every a/R★ from it): Rp/R★ 0.01051 +0.00026 −0.00024, i 88.70 +0.08 −0.11°, b 0.585 +0.033 −0.028, a/R★ 25.87 +0.42 −0.73.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 553.6 m/s, mass < 8.235 M Jup (95%), e held. The catalogue: K 0.27314 m/s, 0.00402415 M Jup, e 0.19.

![Kepler-126 c folded, Kepler](figures/Kepler-126_c_kepler_fold.svg)

## Kepler-126 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | 15 | 3.6 | 0.01716 +0.00014 −0.00013 | 89.82 +0.11 −0.10 | 0.227 +0.112 −0.128 | 70.63 +1.51 −2.33 | 10.754 +0.040 −0.036 | 295 +5 −4 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 3.8 yr; T0 2455780.024591 ± 0.001160, P 100.28285920 ± 3.0e-4 d; χ²ᵣ 3.787, scatter 7.294 min (median error 3.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -79900 ± 45400 ms/yr (ΔBIC -9.004).

![O − C of Kepler-126 d](figures/Kepler-126_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.685 +0.034 −0.057 g/cm³, every a/R★ from it): Rp/R★ 0.01661 +0.00018 −0.00019, i 89.85 +0.10 −0.10°, b 0.190 +0.117 −0.124, a/R★ 71.40 +1.16 −2.02.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 486.7 m/s, mass < 12.04 M Jup (95%), e held. The catalogue: K 7.01731 m/s, 0.17175992 M Jup, e 0.02.

![Kepler-126 d folded, Kepler](figures/Kepler-126_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-126 b, Kepler-126 c, Kepler-126 d subtracted; 128,092 points over 1849.75 d, white noise 1150 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Listed: 66.17253 d (1543 ppm, SNR 11.82, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.17253 d | 1543 | 1.67 | 11.82 | 3 | threshold (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 27, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.1σ (497 and 2364 ppm): an eclipsing binary at 132.3451 d?) |
| 88.23033 d | 1260 | 1.96 | 10.61 | 3 | unstable (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, -6.5σ; another planet's transit or a gap's edge?)) |
| 58.82022 d | 1260 | 1.96 | 10.61 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, -6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (2289 and 1080 ppm): an eclipsing binary at 117.6404 d?) |
| 83.84384 d | 1441 | 2.08 | 10.59 | 2 | unstable (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (2117 and 614 ppm): an eclipsing binary at 167.6877 d?) |
| 44.11579 d | 1493 | 1.27 | 10.51 | 4 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 25.3) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-126 b, Kepler-126 c, Kepler-126 d subtracted; 1,539,940 points over 1470.43 d, white noise 156.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.36595 d | 50.96 | 1.2 | 8.191 | 33 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 38, 28.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.6σ (23 and 81 ppm): an eclipsing binary at 76.7319 d?) |
| 92.25178 d | 50.65 | 5.38 | 7.913 | 12 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 8.4σ; another planet's transit or a gap's edge?)) |
| 61.79554 d | 46.52 | 2.56 | 7.423 | 20 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 23, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (68 and 28 ppm): an eclipsing binary at 123.5911 d?) |
| 51.023 d | 38.61 | 2.61 | 6.987 | 26 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 23.8; odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (12 and 63 ppm): an eclipsing binary at 102.0460 d?) |
| 3.558875 d | 13.21 | 1.08 | 6.598 | 314 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 413, 32.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-126 b, Kepler-126 c, Kepler-126 d subtracted; 1,667,945 points over 5579.6 d, white noise 157.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.93654 d | 103.4 | 0.796 | 10.68 | 18 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 20, 40.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 7.3σ (40 and 179 ppm): an eclipsing binary at 143.8731 d?) |
| 33.34348 d | 49.07 | 1.23 | 8.918 | 42 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 23.9; odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (20 and 74 ppm): an eclipsing binary at 66.6870 d?) |
| 92.24815 d | 50.33 | 5.38 | 8.834 | 16 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 9.3σ; another planet's transit or a gap's edge?)) |
| 38.36524 d | 50.58 | 1.2 | 8.766 | 37 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 38, 28.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.5σ (25 and 77 ppm): an eclipsing binary at 76.7305 d?) |
| 61.79537 d | 46.76 | 2.56 | 8.166 | 22 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 23, 15.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (68 and 28 ppm): an eclipsing binary at 123.5907 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

