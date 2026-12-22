# Kepler-61

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271537530 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006960913 | 25 | 29 min, 59 s | 641,608 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 21.51 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-61 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | 22 | 6.91 | 0.03428 +0.00076 −0.00080 | 89.75 +0.12 −0.09 | 0.395 +0.110 −0.182 | 92.13 +5.44 −5.35 | 4.741 +0.062 −0.060 | 1175 +53 −54 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.8 yr; T0 2455822.476151 ± 0.001270, P 59.87793450 ± 1.8e-4 d; χ²ᵣ 1.88, scatter 7.612 min (median error 6.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): 80510 ± 32900 ms/yr (ΔBIC -8.145).

![O − C of Kepler-61 b](figures/Kepler-61_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-61 b folded, Kepler](figures/Kepler-61_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-61 b subtracted; 36,401 points over 52.6539 d, white noise 24150 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.51357 d | 13100 | 0.534 | 5.705 | 9 | candidate |
| 13.88361 d | 12460 | 1.23 | 5.513 | 4 | candidate |
| 21.7148 d | 12440 | 1.83 | 5.274 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 8.875711 d | 13680 | 0.617 | 5.255 | 6 | candidate |
| 26.31173 d | 13060 | 1.95 | 5.187 | 2 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-61 b subtracted; 639,702 points over 1426.42 d, white noise 334.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.93783 d | 205.3 | 2.66 | 6.79 | 26 | candidate |
| 9.667159 d | 195.7 | 0.644 | 6.781 | 42 | candidate |
| 39.77893 d | 232.7 | 1.62 | 6.521 | 30 | alias (one transit deviates (epoch 26, 6.7σ; another planet's transit or a gap's edge?)) |
| 33.37637 d | 217.7 | 1.53 | 6.51 | 38 | candidate |
| 32.14633 d | 169 | 2.3 | 6.42 | 39 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-61 b subtracted; 676,379 points over 5594.69 d, white noise 337.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.667157 d | 189.2 | 0.697 | 6.861 | 47 | candidate |
| 51.93797 d | 204.2 | 2.66 | 6.776 | 27 | candidate |
| 39.77886 d | 236.2 | 1.62 | 6.672 | 32 | alias (one transit deviates (epoch 26, 6.8σ; another planet's transit or a gap's edge?)) |
| 33.37654 d | 227.1 | 1.41 | 6.568 | 34 | alias |
| 22.77074 d | 225.1 | 1.01 | 6.511 | 22 | alias (one transit deviates (epoch 45, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

