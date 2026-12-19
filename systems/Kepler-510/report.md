# Kepler-510

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121327187 | 8 | 30 min, 2 min | 126,261 | 2458683 to 2460533 |
| Kepler | kplr004143755 | 40 | 29 min, 59 s | 1,414,702 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.686 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-510 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.32) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | 65 | 7.61 | 0.01576 +0.00010 −0.00010 | 89.74 +0.18 −0.28 | 0.086 +0.090 −0.061 | 18.92 +0.11 −0.21 | 7.984 +0.029 −0.024 | 248 +3 −3 | ok, not converged, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.32; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 52 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 65 times over 3.8 yr; T0 2455784.751455 ± 0.000782, P 19.55657099 ± 3.9e-5 d; χ²ᵣ 1.534, scatter 11.55 min (median error 7.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10580 ± 6280 ms/yr (ΔBIC -0.1876).

![O − C of Kepler-510 b](figures/Kepler-510_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1497 m/s, mass < 18.33 M Jup (95%), e held.

![Kepler-510 b folded, Kepler](figures/Kepler-510_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-510 b subtracted; 125,705 points over 1849.77 d, white noise 2466 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.49884 d | 1054 | 8.37 | 9.897 | 3 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 16, -5.3σ; another planet's transit or a gap's edge?)) |
| 77.37601 d | 1329 | 9.09 | 9.722 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 71.62775 d | 1082 | 7.7 | 9.706 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 22, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (1743 and 745 ppm): an eclipsing binary at 143.2555 d?) |
| 78.80456 d | 995.9 | 8.38 | 9.369 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 9, -5.0σ; another planet's transit or a gap's edge?)) |
| 56.27452 d | 944.4 | 6.49 | 8.987 | 4 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 14.4; odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (150 and 1210 ppm): an eclipsing binary at 112.5490 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-510 b subtracted; 1,409,999 points over 1470.43 d, white noise 329.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.39898 d | 65.93 | 1.17 | 7.555 | 38 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 51, 22.0σ; another planet's transit or a gap's edge?)) |
| 39.21123 d | 54.81 | 2.24 | 7.469 | 33 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 37, 18.1σ; another planet's transit or a gap's edge?)) |
| 57.34513 d | 56.6 | 2.55 | 6.682 | 22 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 25, 22.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 10.73643 d | 30.09 | 1.58 | 6.399 | 109 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 136, 16.8σ; another planet's transit or a gap's edge?)) |
| 2.063698 d | 11.61 | 1.84 | 6.166 | 607 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 712, 22.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-510 b subtracted; 1,536,353 points over 5579.6 d, white noise 334.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.22214 d | 51.93 | 2.81 | 6.29 | 23 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 24, 13.2σ; another planet's transit or a gap's edge?)) |
| 45.36585 d | 19.48 | 10.2 | 5.881 | 31 | alias (one transit deviates (epoch 25, 3.0σ; another planet's transit or a gap's edge?); odd/even transits offset by -286.7 min (4.1σ): an eccentric eclipsing binary at 90.7317 d?) |
| 28.12762 d | 17.09 | 8.04 | 5.699 | 52 | alias |
| 27.40782 d | 19.41 | 6.77 | 5.618 | 50 | alias |
| 29.38586 d | 24.6 | 4.43 | 5.526 | 50 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

