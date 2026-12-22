# Kepler-476

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271430806 | 9 | 30 min, 10 min, 2 min | 88,208 | 2458683 to 2460559 |
| Kepler | kplr008107380 | 24 | 29 min, 59 s | 600,405 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 8.389 ppt. ZTF g: 9.111 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 4.158 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-476 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | 85 | 7.04 | 0.02425 +0.00045 −0.00026 | 89.37 +0.45 −0.55 | 0.248 +0.190 −0.176 | 22.68 +0.68 −1.56 | 4.690 +0.030 −0.030 | 588 +22 −13 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**All missions on one line:** 85 times over 3.9 yr; T0 2455633.510247 ± 0.000571, P 14.00638175 ± 2.0e-5 d; χ²ᵣ 1.38, scatter 8.606 min (median error 7.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3463 ± 3650 ms/yr (ΔBIC 3.197).

![O − C of Kepler-476 b](figures/Kepler-476_b_oc.svg)

**Velocities:** no velocities.

![Kepler-476 b folded, Kepler](figures/Kepler-476_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-476 b subtracted; 87,800 points over 1875.84 d, white noise 6629 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.1059 d | 7071 | 6.69 | 8.108 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 8, 2.7σ; another planet's transit or a gap's edge?)) |
| 87.63054 d | 9758 | 5.67 | 7.884 | 3 | candidate (single event: one transit carries 88% of the SNR²) |
| 90.83006 d | 7921 | 2.89 | 7.838 | 2 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 7, 3.3σ; another planet's transit or a gap's edge?)) |
| 99.62485 d | 10760 | 2.57 | 7.831 | 3 | alias (single event: one transit carries 73% of the SNR²) |
| 77.88908 d | 7066 | 3.41 | 7.813 | 3 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-476 b subtracted; 598,967 points over 1459.45 d, white noise 170.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.15325 d | 74.06 | 1.04 | 6.094 | 45 | alias |
| 2.072578 d | 41.98 | 0.477 | 5.584 | 185 | candidate |
| 2.697805 d | 37.44 | 0.744 | 5.483 | 142 | candidate |
| 5.359504 d | 40.2 | 1.2 | 5.315 | 144 | alias |
| 1.481739 d | 28.35 | 0.668 | 5.285 | 254 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-476 b subtracted; 687,030 points over 5594.69 d, white noise 174.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.23197 d | 90.22 | 5.34 | 6.199 | 17 | candidate |
| 40.66609 d | 60.61 | 3.98 | 5.294 | 37 | alias |
| 42.80127 d | 81.45 | 2.29 | 5.18 | 32 | alias |
| 52.27233 d | 50.91 | 6.26 | 5.044 | 32 | alias |
| 73.38775 d | 68.09 | 4.46 | 4.569 | 21 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

