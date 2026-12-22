# Kepler-911

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171029578 | 9 | 30 min, 2 min | 131,640 | 2458683 to 2460559 |
| Kepler | kplr005561278 | 25 | 29 min, 59 s | 547,218 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.408 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-911 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.28) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | 52 | 17.3 | 0.01359 +0.00026 −0.00021 | 87.26 +0.16 −0.17 | 0.820 +0.016 −0.018 | 17.12 +0.69 −0.67 | 5.408 +0.094 −0.080 | 185 +7 −6 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.28; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 52 times over 4.0 yr; T0 2455589.139592 ± 0.001670, P 20.31058397 ± 7.6e-5 d; χ²ᵣ 1.169, scatter 20.59 min (median error 17.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13420 ± 13400 ms/yr (ΔBIC 2.776).

![O − C of Kepler-911 b](figures/Kepler-911_b_oc.svg)

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1188 m/s, mass < 19.42 M Jup (95%), e held.

![Kepler-911 b folded, Kepler](figures/Kepler-911_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-911 b subtracted; 131,129 points over 1875.84 d, white noise 2630 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.0416 d | 4715 | 3.45 | 15.1 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 25.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 27.7σ (1147 and 25860 ppm): an eclipsing binary at 198.0832 d?) |
| 64.08574 d | 4715 | 3.45 | 15.1 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 25.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 27.7σ (1147 and 25870 ppm): an eclipsing binary at 128.1715 d?) |
| 84.57823 d | 4840 | 2.92 | 14.94 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 26.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.1σ; odd/even depths differ by 28.3σ (1134 and 27715 ppm): an eclipsing binary at 169.1565 d?) |
| 92.78567 d | 4359 | 3.46 | 14.9 | 2 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 25.5σ; another planet's transit or a gap's edge?)) |
| 62.57507 d | 4761 | 2.92 | 14.6 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 26.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-911 b subtracted; 545,003 points over 1470.42 d, white noise 74.89 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7757471 d | 7.589 | 1.71 | 5.748 | 1596 | alias |
| 6.078526 d | 20.8 | 1.38 | 5.145 | 175 | alias |
| 11.82333 d | 15.5 | 5.42 | 5.047 | 107 | alias |
| 13.71995 d | 12.88 | 7.95 | 4.678 | 90 | candidate |
| 14.19683 d | 26.38 | 1.64 | 4.638 | 86 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-911 b subtracted; 676,387 points over 5605.67 d, white noise 79.16 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.97854 d | 36.32 | 3.41 | 5.194 | 32 | candidate |
| 56.7399 d | 36.55 | 3.71 | 4.898 | 27 | candidate |
| 45.36392 d | 34.1 | 3.31 | 4.724 | 33 | alias |
| 59.4593 d | 33.7 | 3.47 | 4.315 | 27 | alias |
| 47.64392 d | 29.36 | 3.5 | 4.033 | 32 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

