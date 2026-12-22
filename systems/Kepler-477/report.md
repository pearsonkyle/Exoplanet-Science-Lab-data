# Kepler-477

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158633329 | 6 | 30 min, 2 min | 86,718 | 2458683 to 2460559 |
| Kepler | kplr006851425 | 24 | 29 min, 59 s | 601,740 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 33.14 ppt. ZTF g: no period in 7 seasons, rms beyond its errors 26.22 mmag (an upper bound). ZTF r: 2.908 d in 1 of 8 seasons (not reliable), rms beyond its errors 48.4 mmag (an upper bound).

## Kepler-477 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | 105 | 6.83 | 0.02271 +0.00026 −0.00027 | 89.46 +0.30 −0.25 | 0.242 +0.099 −0.130 | 25.56 +0.59 −0.75 | 3.301 +0.026 −0.024 | 516 +12 −12 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 35 windows (the model integrates over the longer exposure).

**All missions on one line:** 105 times over 3.9 yr; T0 2455584.347815 ± 0.000407, P 11.11991889 ± 1.1e-5 d; χ²ᵣ 1.061, scatter 8.448 min (median error 6.83 min). No flag.

No period stands out in the O − C.

Period change (not significant): -94.15 ± 2130 ms/yr (ΔBIC 4.652).

![O − C of Kepler-477 b](figures/Kepler-477_b_oc.svg)

**Velocities:** no velocities.

![Kepler-477 b folded, Kepler](figures/Kepler-477_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-477 b subtracted; 86,240 points over 1875.84 d, white noise 20840 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.89658 d | 39750 | 1.5 | 10.1 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 82.38624 d | 39700 | 1.5 | 10.1 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 96.9243 d | 37440 | 1.39 | 9.986 | 2 | untested (single event: one transit carries 67% of the SNR²) |
| 68.6552 d | 41200 | 1.27 | 9.932 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 49.93105 d | 41220 | 1.27 | 9.928 | 2 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-477 b subtracted; 600,278 points over 1459.45 d, white noise 150.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.76111 d | 178.9 | 0.471 | 6.512 | 11 | candidate |
| 12.9463 d | 83.66 | 0.823 | 6.382 | 29 | candidate |
| 2.270501 d | 41.35 | 0.497 | 6.05 | 170 | alias |
| 0.7560602 d | 25.38 | 0.375 | 6.004 | 500 | alias |
| 10.23785 d | 56.78 | 1.05 | 5.863 | 46 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-477 b subtracted; 686,783 points over 5594.69 d, white noise 152.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.45956 d | 110.9 | 1.85 | 5.484 | 20 | candidate |
| 28.48335 d | 61.4 | 2.14 | 5.412 | 48 | alias |
| 42.00073 d | 79.86 | 1.72 | 5.02 | 32 | alias |
| 39.58318 d | 121.9 | 0.627 | 4.938 | 13 | candidate |
| 32.57994 d | 82.52 | 1.2 | 4.852 | 27 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

