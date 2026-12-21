# Kepler-248

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275493574 | 2 | 2 min | 36,398 | 2460507 to 2460559 |
| Kepler | kplr007825899 | 29 | 29 min, 59 s | 862,297 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 27.64 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 1.195 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-248 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 191 | 161 | 8.58 | 0.03351 +0.00044 −0.00051 | 89.62 +0.26 −0.36 | 0.109 +0.102 −0.076 | 16.61 +0.25 −0.27 | 2.973 +0.037 −0.036 | 1123 +30 −34 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler fit: 81 of 161 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 161 times over 4.0 yr; T0 2455719.874111 ± 0.000522, P 6.30820386 ± 8.5e-6 d; χ²ᵣ 1.409, scatter 12.9 min (median error 8.58 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 660.3 ± 1400 ms/yr (ΔBIC 4.767).

![O − C of Kepler-248 b](figures/Kepler-248_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.351 +0.085 −0.130 g/cm³, every a/R★ from it): Rp/R★ 0.03324 +0.00076 −0.00076, i 89.51 +0.35 −0.38°, b 0.147 +0.110 −0.103, a/R★ 17.04 +0.20 −0.32.

**Velocities:** no velocities.

![Kepler-248 b folded, Kepler](figures/Kepler-248_b_kepler_fold.svg)

## Kepler-248 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | 77 | 4.88 | 0.04524 +0.00043 −0.00043 | 89.75 +0.18 −0.21 | 0.141 +0.114 −0.099 | 31.94 +0.35 −0.69 | 4.020 +0.027 −0.024 | 2047 +39 −38 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

**All missions on one line:** 77 times over 4.0 yr; T0 2455723.106870 ± 0.000389, P 16.23947789 ± 1.6e-5 d; χ²ᵣ 1.276, scatter 6.178 min (median error 4.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2082 ± 2520 ms/yr (ΔBIC 3.474).

![O − C of Kepler-248 c](figures/Kepler-248_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.351 +0.085 −0.130 g/cm³, every a/R★ from it): Rp/R★ 0.04524 +0.00051 −0.00052, i 89.76 +0.16 −0.20°, b 0.132 +0.108 −0.090, a/R★ 32.00 +0.38 −0.60.

**Velocities:** no velocities.

![Kepler-248 c folded, Kepler](figures/Kepler-248_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-248 b, Kepler-248 c subtracted; 36,235 points over 52.6538 d, white noise 31830 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.58079 d | 17800 | 1.44 | 5.566 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 3.914413 d | 11160 | 0.686 | 5.015 | 13 | alias |
| 5.701379 d | 14850 | 0.544 | 5.006 | 9 | unstable |
| 5.401655 d | 13550 | 0.648 | 4.959 | 9 | alias |
| 5.873859 d | 19050 | 0.349 | 4.844 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-248 b, Kepler-248 c subtracted; 860,172 points over 1459.45 d, white noise 442.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.86735 d | 217.7 | 4.21 | 8.666 | 43 | threshold |
| 60.7607 d | 524.3 | 1.47 | 7.15 | 16 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |
| 95.89915 d | 476.9 | 1.69 | 6.564 | 14 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 10, 6.5σ; another planet's transit or a gap's edge?)) |
| 2.704016 d | 101.8 | 0.878 | 5.836 | 211 | candidate (one transit deviates (epoch 364, 5.9σ; another planet's transit or a gap's edge?)) |
| 1.200586 d | 54.98 | 1.34 | 5.824 | 877 | alias (one transit deviates (epoch 459, -6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-248 b, Kepler-248 c subtracted; 896,767 points over 5594.69 d, white noise 446 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.86697 d | 218.4 | 4.2 | 8.531 | 44 | threshold |
| 77.38334 d | 489.7 | 1.85 | 7.005 | 14 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 12, 9.6σ; another planet's transit or a gap's edge?)) |
| 60.76195 d | 460.1 | 1.79 | 6.901 | 17 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |
| 45.36851 d | 312.4 | 2.07 | 6.765 | 29 | candidate |
| 34.15398 d | 315 | 1.41 | 6.668 | 38 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 28, 10.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

