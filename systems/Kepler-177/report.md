# Kepler-177

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158172348 | 5 | 2 min | 81,338 | 2460313 to 2460559 |
| Kepler | kplr008806123 | 26 | 29 min, 59 s | 703,987 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 19.56 ppt. ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-177 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 25 | 18.9 | 0.02535 +0.00053 −0.00055 | 89.19 +0.23 −0.16 | 0.480 +0.074 −0.113 | 34.27 +2.01 −1.65 | 7.446 +0.106 −0.113 | 642 +27 −28 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 25 times over 3.7 yr; T0 2455745.900561 ± 0.002570, P 36.85697287 ± 2.2e-4 d; χ²ᵣ 0.9061, scatter 22.25 min (median error 18.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): 72760 ± 41600 ms/yr (ΔBIC 0.1561).

![O − C of Kepler-177 b](figures/Kepler-177_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.584 +0.049 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.02489 +0.00062 −0.00061, i 89.30 +0.15 −0.13°, b 0.424 +0.066 −0.085, a/R★ 34.73 +0.94 −0.86.

**Velocities:** no velocities.

![Kepler-177 b folded, Kepler](figures/Kepler-177_b_kepler_fold.svg)

## Kepler-177 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.19) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 25 | 3.61 | 0.06059 +0.00079 −0.00070 | 88.79 +0.04 −0.04 | 0.887 +0.008 −0.007 | 41.96 +0.98 −1.03 | 5.226 +0.053 −0.058 | 3671 +97 −85 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.19; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 3.8 yr; T0 2455673.584539 ± 0.001410, P 49.41121774 ± 1.6e-4 d; χ²ᵣ 8.149, scatter 10.03 min (median error 3.61 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -109600 ± 29300 ms/yr (ΔBIC -111.2).

![O − C of Kepler-177 c](figures/Kepler-177_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.584 +0.049 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.06076 +0.00074 −0.00079, i 88.80 +0.04 −0.04°, b 0.886 +0.008 −0.009, a/R★ 42.23 +1.14 −1.05.

**Velocities:** no velocities.

![Kepler-177 c folded, Kepler](figures/Kepler-177_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-177 b, Kepler-177 c subtracted; 80,895 points over 246.343 d, white noise 19590 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.15953 d | 21460 | 3.5 | 8.454 | 2 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 4.6σ (90107 and 18746 ppm): an eclipsing binary at 128.3191 d?) |
| 32.08533 d | 9668 | 2.75 | 6.924 | 4 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.7σ (5051 and 25444 ppm): an eclipsing binary at 64.1707 d?) |
| 85.92717 d | 7515 | 6.29 | 6.541 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 29.33948 d | 16750 | 0.793 | 6.192 | 3 | candidate (single event: one transit carries 80% of the SNR²) |
| 29.0371 d | 8447 | 2.24 | 6.018 | 4 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-177 b, Kepler-177 c subtracted; 702,079 points over 1459.46 d, white noise 342.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.77095 d | 417.9 | 1.18 | 7.957 | 13 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 14, 13.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 4.2σ (221 and 668 ppm): an eclipsing binary at 119.5419 d?) |
| 95.4043 d | 314.4 | 3.07 | 7.498 | 11 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 9, 9.6σ; another planet's transit or a gap's edge?)) |
| 14.8427 d | 191.6 | 1.08 | 7.186 | 42 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 59, 15.5σ; another planet's transit or a gap's edge?)) |
| 36.14003 d | 268.5 | 1.32 | 7.17 | 28 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 24, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.2σ (147 and 388 ppm): an eclipsing binary at 72.2801 d?) |
| 33.12968 d | 226.2 | 1.64 | 6.966 | 33 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 26, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (120 and 339 ppm): an eclipsing binary at 66.2594 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-177 b, Kepler-177 c subtracted; 783,281 points over 5594.69 d, white noise 956.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.14006 d | 270.1 | 1.32 | 7.208 | 31 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 24, 14.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.1σ (149 and 385 ppm): an eclipsing binary at 72.2801 d?) |
| 14.92151 d | 158.5 | 1.19 | 6.258 | 61 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 58, 13.9σ; another planet's transit or a gap's edge?)) |
| 34.03286 d | 192.8 | 1.85 | 6.034 | 35 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 25, 11.9σ; another planet's transit or a gap's edge?)) |
| 44.00912 d | 248.3 | 1.41 | 5.978 | 24 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 20, 7.2σ; another planet's transit or a gap's edge?)) |
| 28.99572 d | 151.1 | 1.9 | 5.34 | 44 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

