# Kepler-481

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26541093 | 9 | 30 min, 10 min, 2 min | 81,540 | 2458683 to 2460559 |
| Kepler | kplr011402995 | 24 | 29 min, 59 s | 594,246 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.49 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 3.905 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-481 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | 103 | 10.8 | 0.02006 +0.00026 −0.00028 | 88.65 +0.46 −0.34 | 0.386 +0.078 −0.119 | 16.42 +0.73 −0.63 | 4.415 +0.042 −0.029 | 402 +10 −11 | ok, 103 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 103 times over 3.9 yr; T0 2455686.286166 ± 0.000757, P 10.06084291 ± 1.8e-5 d; χ²ᵣ 1.206, scatter 13.34 min (median error 10.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4410 ± 3310 ms/yr (ΔBIC 2.49).

![O − C of Kepler-481 b](figures/Kepler-481_b_oc.svg)

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 32400 m/s, mass < 435.7 M Jup (95%), e held.

![Kepler-481 b folded, Kepler](figures/Kepler-481_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-481 b subtracted; 81,108 points over 1875.84 d, white noise 52940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.45. Listed: 91.43401 d (26410 ppm, SNR 10.57, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.43401 d | 26410 | 0.606 | 10.57 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 6.288156 d | 7456 | 0.911 | 9.623 | 26 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 295, 19.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.8σ (13197 and 4050 ppm): an eclipsing binary at 12.5763 d?) |
| 1.787671 d | 3539 | 0.771 | 8.572 | 97 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 1040, 21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1952 and 4925 ppm): an eclipsing binary at 3.5753 d?) |
| 6.356055 d | 7286 | 0.639 | 8.267 | 27 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 292, 20.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (2976 and 12812 ppm): an eclipsing binary at 12.7121 d?) |
| 0.5958545 d | 2341 | 0.522 | 8.024 | 290 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 3.0) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-481 b subtracted; 592,769 points over 1459.45 d, white noise 163.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.30328 d | 100.6 | 3.5 | 6.309 | 17 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 3, 8.8σ; another planet's transit or a gap's edge?)) |
| 10.15637 d | 54.42 | 1.55 | 6.024 | 116 | residue |
| 99.00237 d | 147 | 2.48 | 5.997 | 11 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 2, 5.4σ; another planet's transit or a gap's edge?)) |
| 0.5308485 d | 22.84 | 0.442 | 5.839 | 716 | alias |
| 3.405847 d | 41.61 | 0.807 | 5.613 | 109 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-481 b subtracted; 674,106 points over 5594.69 d, white noise 172.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.06957 d | 96.45 | 3.58 | 5.891 | 19 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 3, 8.9σ; another planet's transit or a gap's edge?)) |
| 70.28789 d | 117.5 | 2.04 | 5.663 | 19 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 3, 6.7σ; another planet's transit or a gap's edge?)) |
| 63.91764 d | 87.08 | 2.53 | 4.988 | 24 | alias |
| 79.70183 d | 102.6 | 3.07 | 4.898 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 3, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (175 and 13 ppm): an eclipsing binary at 159.4037 d?) |
| 30.24114 d | 75.29 | 1.54 | 4.645 | 43 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

