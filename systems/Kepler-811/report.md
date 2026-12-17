# Kepler-811

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351908051 | 11 | 30 min, 10 min, 2 min | 98,788 | 2458683 to 2460559 |
| Kepler | kplr010586208 | 14 | 29 min, 59 s | 93,211 | 2454965 to 2456424 |

## Kepler-811 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.64) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | 34 | 18.3 | 0.02089 +0.00038 −0.00039 | 88.23 +0.15 −0.14 | 0.728 +0.028 −0.032 | 23.62 +1.01 −0.96 | 5.471 +0.083 −0.095 | 437 +16 −16 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.64; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.6 yr; T0 2455733.663355 ± 0.002190, P 23.58449749 ± 1.3e-4 d; χ²ᵣ 1.129, scatter 20.36 min (median error 18.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -25350 ± 25100 ms/yr (ΔBIC 2.372).

![O − C of Kepler-811 b](figures/Kepler-811_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-811 b folded, Kepler](figures/Kepler-811_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-811 b subtracted; 98,232 points over 1875.84 d, white noise 8109 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.50296 d | 16890 | 2.64 | 9.937 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 96.75444 d | 16890 | 2.64 | 9.937 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 99.42825 d | 9113 | 2.69 | 9.2 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 11, -4.3σ; another planet's transit or a gap's edge?)) |
| 98.19161 d | 8445 | 4.1 | 8.742 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 7, 3.4σ; another planet's transit or a gap's edge?)) |
| 65.22658 d | 9544 | 2.67 | 7.969 | 2 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-811 b subtracted; 92,950 points over 1459.45 d, white noise 184 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.30281 d | 84.82 | 3.33 | 6.088 | 33 | candidate |
| 14.57208 d | 88.19 | 1.16 | 5.478 | 26 | alias |
| 4.490287 d | 40.5 | 1.59 | 5.435 | 236 | alias |
| 4.002916 d | 56.48 | 0.747 | 5.432 | 7 | alias |
| 18.51419 d | 78.07 | 1.75 | 5.353 | 57 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

