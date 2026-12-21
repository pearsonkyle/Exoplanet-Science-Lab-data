# Kepler-22

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158984573 | 11 | 30 min, 2 min | 166,167 | 2458711 to 2460559 |
| Kepler | kplr010593626 | 44 | 29 min, 59 s | 1,692,718 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.987 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-22 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | 4 | 3.19 | 0.02311 +0.00032 −0.00033 | 89.79 +0.01 −0.01 | 0.763 +0.021 −0.022 | 205.43 +7.10 −7.67 | 7.358 +0.080 −0.077 | 534 +15 −15 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 2.4 yr; T0 2455546.425112 ± 0.002320, P 289.86440017 ± 2.1e-3 d; χ²ᵣ 3.931, scatter 4.524 min (median error 3.19 min). No flag.

![O − C of Kepler-22 b](figures/Kepler-22_b_oc.svg)

**Transits and velocities in one fit** (47 velocities: HARPN HARPN · DRS 3.3.12, 47; left out as too coarse for this planet: HARPN HARPN · DRS 0.3.7, Gaia RVS): the amplitude is not measured: K < 5.057 m/s, mass < 0.0807 M Jup (95%), e 0.821 +0.069 −0.109, ω 200.5 +112.2 −11.8°. The catalogue: K 1.6 m/s, 0.0286318 M Jup, e 0.72.

![Kepler-22 b folded, Kepler](figures/Kepler-22_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-22 b subtracted; 165,404 points over 1847.8 d, white noise 2037 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.48339 d | 1409 | 1.68 | 7.881 | 3 | alias (single event: one transit carries 72% of the SNR²) |
| 57.72369 d | 1228 | 1.84 | 7.878 | 4 | alias (single event: one transit carries 64% of the SNR²; odd/even depths differ by 3.8σ; odd/even depths differ by 3.5σ (1763 and 678 ppm): an eclipsing binary at 115.4474 d?) |
| 76.96455 d | 1486 | 1.55 | 7.736 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 13, -3.2σ; another planet's transit or a gap's edge?)) |
| 94.7125 d | 1346 | 3.01 | 7.474 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 92.49504 d | 1288 | 1.84 | 7.408 | 3 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-22 b subtracted; 1,686,844 points over 1470.43 d, white noise 292.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.93728 d | 110.3 | 0.796 | 8.088 | 20 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 24, 19.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.4σ (43 and 164 ppm): an eclipsing binary at 119.8746 d?) |
| 87.96491 d | 84.25 | 2.01 | 7.453 | 13 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 16.1σ; another planet's transit or a gap's edge?)) |
| 78.80394 d | 95.69 | 1.15 | 6.906 | 14 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 14.1σ; another planet's transit or a gap's edge?)) |
| 61.07395 d | 23.64 | 8.72 | 6.769 | 20 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 4, 6.8σ; another planet's transit or a gap's edge?)) |
| 65.04103 d | 72.59 | 1.32 | 6.761 | 19 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 22, 13.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-22 b subtracted; 1,852,132 points over 5605.67 d, white noise 300.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.75736 d | 88.94 | 1.08 | 7.32 | 19 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 22, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.5σ (44 and 129 ppm): an eclipsing binary at 131.5147 d?) |
| 56.9129 d | 47.18 | 3.2 | 7.141 | 25 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 17.5; odd/even depths differ by 3.1σ (70 and 29 ppm): an eclipsing binary at 113.8258 d?) |
| 66.75003 d | 36.55 | 5.3 | 7.043 | 21 | candidate (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 13.2; odd/even depths differ by 3.4σ; odd/even depths differ by 3.1σ (19 and 52 ppm): an eclipsing binary at 133.5001 d?) |
| 78.01054 d | 40.2 | 4.19 | 6.972 | 20 | candidate |
| 57.20503 d | 61.6 | 1.74 | 6.961 | 27 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 25, 16.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

