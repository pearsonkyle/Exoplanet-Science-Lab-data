# Kepler-95

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164726946 | 10 | 30 min, 2 min, 3 min | 137,006 | 2458683 to 2460559 |
| Kepler | kplr008349582 | 46 | 29 min, 59 s | 1,787,460 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.6 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-95 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 5.1) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | 109 | 2.98 | 0.02244 +0.00021 −0.00018 | 87.35 +0.19 −0.17 | 0.737 +0.021 −0.026 | 15.97 +0.61 −0.56 | 3.913 +0.021 −0.019 | 504 +9 −8 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.1; 7.1 and above the same search at other phases are needed).

Kepler fit: 37 of 109 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 109 times over 3.9 yr; T0 2455725.491565 ± 0.000281, P 11.52308118 ± 8.8e-6 d; χ²ᵣ 2.385, scatter 5.202 min (median error 2.98 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 201.8 ± 1570 ms/yr (ΔBIC 4.652).

![O − C of Kepler-95 b](figures/Kepler-95_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1218 m/s, mass < 14.02 M Jup (95%), e held. The catalogue: K 3.36 m/s, 0.041 M Jup, e 0.

![Kepler-95 b folded, Kepler](figures/Kepler-95_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-95 b subtracted; 136,515 points over 1875.82 d, white noise 2838 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.75109 d | 1189 | 5.86 | 6.719 | 3 | alias (single event: one transit carries 76% of the SNR²) |
| 44.87604 d | 750.1 | 5.4 | 6.414 | 5 | alias (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.0σ (1203 and 485 ppm): an eclipsing binary at 89.7521 d?) |
| 81.31238 d | 1156 | 2.99 | 6.288 | 4 | candidate (single event: one transit carries 64% of the SNR²) |
| 40.65667 d | 999.3 | 2.34 | 6.286 | 7 | candidate (single event: one transit carries 54% of the SNR²) |
| 45.88727 d | 559.1 | 5.85 | 6.006 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-95 b subtracted; 1,781,404 points over 1470.43 d, white noise 368.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.5652 d | 147.2 | 0.841 | 7.224 | 16 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 18, 19.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (87 and 233 ppm): an eclipsing binary at 155.1304 d?) |
| 80.50693 d | 41.51 | 7.8 | 6.424 | 16 | alias |
| 3.405192 d | 22.51 | 1.02 | 5.903 | 363 | alias (one transit deviates (epoch 288, 4.5σ; another planet's transit or a gap's edge?)) |
| 5.518847 d | 24.26 | 1.36 | 5.767 | 229 | alias |
| 5.950172 d | 11.18 | 6.56 | 5.637 | 214 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-95 b subtracted; 1,918,781 points over 5605.67 d, white noise 371.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.51036 d | 63.28 | 3.9 | 6.836 | 18 | candidate |
| 27.12522 d | 51.46 | 1.59 | 6.115 | 54 | candidate |
| 61.1696 d | 35.63 | 6.55 | 5.726 | 28 | candidate |
| 19.66853 d | 26.66 | 3.76 | 5.717 | 79 | alias |
| 31.30729 d | 41.26 | 2.32 | 5.703 | 50 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

