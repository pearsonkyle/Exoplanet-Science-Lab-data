# Kepler-473

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120961632 | 8 | 30 min, 10 min, 2 min | 66,541 | 2458683 to 2460533 |
| Kepler | kplr003835670 | 28 | 29 min, 59 s | 771,808 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 6.156 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-473 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | 86 | 5.11 | 0.02842 +0.00030 −0.00026 | 88.81 +0.59 −0.54 | 0.295 +0.115 −0.142 | 14.15 +0.47 −0.62 | 7.750 +0.029 −0.023 | 808 +17 −15 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

**All missions on one line:** 86 times over 3.9 yr; T0 2455647.731643 ± 0.000376, P 14.55728196 ± 1.4e-5 d; χ²ᵣ 1.164, scatter 6.006 min (median error 5.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1862 ± 2460 ms/yr (ΔBIC 3.789).

![O − C of Kepler-473 b](figures/Kepler-473_b_oc.svg)

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 2686 m/s, mass < 34.46 M Jup (95%), e held.

![Kepler-473 b folded, Kepler](figures/Kepler-473_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-473 b subtracted; 66,149 points over 1849.77 d, white noise 4315 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Listed: 95.76973 d (6286 ppm, SNR 11.11, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.76973 d | 6286 | 3.55 | 11.11 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 62.44028 d | 5131 | 5.41 | 10.78 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 91.45562 d | 4982 | 5.41 | 10.06 | 2 | alias (single event: one transit carries 88% of the SNR²) |
| 60.97041 d | 4982 | 5.41 | 10.06 | 2 | alias (single event: one transit carries 88% of the SNR²) |
| 73.1645 d | 4982 | 5.41 | 10.06 | 2 | alias (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.0σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-473 b subtracted; 769,807 points over 1459.45 d, white noise 160 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.178364 d | 42.22 | 1 | 6.141 | 127 | alias |
| 0.7979024 d | 26.75 | 0.471 | 6.096 | 629 | alias |
| 5.008404 d | 17.06 | 6.43 | 6.002 | 253 | alias |
| 11.71617 d | 60.29 | 1.36 | 5.994 | 88 | alias |
| 1.278454 d | 19.91 | 1.31 | 5.918 | 765 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-473 b subtracted; 836,308 points over 5568.63 d, white noise 678.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.09654 d | 90.33 | 4.65 | 6.595 | 17 | candidate (single event: one transit carries 55% of the SNR²) |
| 94.70842 d | 92.16 | 4.28 | 6.019 | 16 | alias |
| 58.94102 d | 90.55 | 2.98 | 5.998 | 23 | alias |
| 67.12853 d | 81.72 | 3.23 | 5.625 | 24 | alias |
| 81.20408 d | 93.59 | 3.44 | 5.548 | 15 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
