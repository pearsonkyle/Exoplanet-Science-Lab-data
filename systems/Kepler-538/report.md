# Kepler-538

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28227113 | 11 | 2 min, 3 min | 184,763 | 2458683 to 2460584 |
| Kepler | kplr011623629 | 27 | 29 min, 59 s | 814,917 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.399 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-538 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.7) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 2.36 | 0.02296 +0.00014 −0.00015 | 89.93 +0.05 −0.08 | 0.083 +0.096 −0.056 | 82.32 +0.53 −0.94 | 6.652 +0.028 −0.025 | 527 +7 −7 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.7; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.6 yr; T0 2455616.842792 ± 0.000762, P 81.73794645 ± 1.8e-4 d; χ²ᵣ 3.559, scatter 4.863 min (median error 2.36 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 33740 ± 31200 ms/yr (ΔBIC -1.525).

![O − C of Kepler-538 b](figures/Kepler-538_b_oc.svg)

**Transits and velocities in one fit** (130 velocities: HIRES · Weiss 2024, 46; HARPN HARPN · DRS 3.3.12, 84; left out as too coarse for this planet: Gaia RVS): K 1.70 +0.41 −0.35 m/s, mass 0.0338 +0.0084 −0.0071 M Jup (10.7 M⊕), e 0.070 +0.067 −0.045 (consistent with zero: under 0.207 at 95%). The catalogue: K 2.09 m/s, 0.04058794 M Jup, e 0.21.

![Kepler-538 b folded, Kepler](figures/Kepler-538_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-538 b subtracted; 184,004 points over 1900.98 d, white noise 1503 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.43376 d | 521.8 | 1.67 | 5.837 | 7 | candidate |
| 35.08711 d | 662.7 | 0.801 | 5.776 | 9 | candidate |
| 93.49538 d | 746.1 | 2.79 | 5.728 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 57.3279 d | 649.8 | 1.68 | 5.623 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 74.23666 d | 706.6 | 3.03 | 5.615 | 2 | unstable (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-538 b subtracted; 812,116 points over 1470.43 d, white noise 231 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.17692 d | 76.06 | 0.987 | 7.602 | 11 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 57.3; odd/even depths differ by 5.9σ; odd/even depths differ by 3.4σ (41 and 108 ppm): an eclipsing binary at 102.3538 d?) |
| 54.60663 d | 34.08 | 4.52 | 7.505 | 21 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (55 and 15 ppm): an eclipsing binary at 109.2133 d?) |
| 65.5308 d | 48.41 | 2.82 | 7.432 | 18 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 16, 10.3σ; another planet's transit or a gap's edge?)) |
| 68.22667 d | 68.02 | 1.39 | 7.352 | 16 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 25.3; odd/even depths differ by 6.3σ; odd/even depths differ by 5.7σ (124 and 18 ppm): an eclipsing binary at 136.4533 d?) |
| 45.12295 d | 24.87 | 5.85 | 7.265 | 26 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 23, 11.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-538 b subtracted; 996,457 points over 5630.8 d, white noise 239.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.74474 d | 48.29 | 3.72 | 8.571 | 18 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (71 and 35 ppm): an eclipsing binary at 185.4895 d?) |
| 28.14031 d | 23.13 | 4.62 | 8.111 | 49 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 37, 12.2σ; another planet's transit or a gap's edge?)) |
| 57.19012 d | 51.36 | 2.3 | 8.077 | 22 | candidate |
| 51.24386 d | 42.61 | 2.4 | 8.016 | 29 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 20, 9.1σ; another planet's transit or a gap's edge?)) |
| 45.52187 d | 52.31 | 1.47 | 7.912 | 34 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 32, 23.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

