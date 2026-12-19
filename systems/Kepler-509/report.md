# Kepler-509

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416283848 | 11 | 30 min, 2 min | 152,247 | 2458683 to 2460559 |
| Kepler | kplr011133306 | 40 | 29 min, 59 s | 1,414,685 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 2.183 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-509 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.44) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 30 | 3.16 | 0.02070 +0.00020 −0.00020 | 88.98 +0.05 −0.05 | 0.788 +0.014 −0.017 | 44.13 +1.38 −1.29 | 4.693 +0.025 −0.022 | 428 +8 −8 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.44; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 23 windows (the model integrates over the longer exposure).

**All missions on one line:** 30 times over 4.0 yr; T0 2455711.335245 ± 0.000435, P 41.74604170 ± 4.8e-5 d; χ²ᵣ 1.503, scatter 5.233 min (median error 3.16 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2068 ± 7210 ms/yr (ΔBIC 3.277).

![O − C of Kepler-509 b](figures/Kepler-509_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1636 m/s, mass < 30.16 M Jup (95%), e held.

![Kepler-509 b folded, Kepler](figures/Kepler-509_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-509 b subtracted; 151,515 points over 1875.82 d, white noise 2241 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.35345 d | 976.1 | 2.74 | 7.314 | 5 | candidate |
| 65.38621 d | 1386 | 1.66 | 7.063 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 83.21941 d | 1184 | 2.51 | 6.685 | 3 | alias |
| 68.54384 d | 1649 | 2.12 | 6.65 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 35.20644 d | 895.9 | 1.6 | 6.508 | 8 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-509 b subtracted; 1,409,392 points over 1470.43 d, white noise 287.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Listed: 63.27875 d (117.6 ppm, SNR 10.58, 17 transits); 54.05055 d (100.9 ppm, SNR 10.48, 18 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.27875 d | 117.6 | 0.862 | 10.58 | 17 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 79.9) |
| 54.05055 d | 100.9 | 1.05 | 10.48 | 18 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 27, 27.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.3σ (137 and 73 ppm): an eclipsing binary at 108.1011 d?) |
| 31.63651 d | 91.95 | 0.582 | 9.416 | 34 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 43.5; odd/even depths differ by 5.2σ; odd/even depths differ by 5.3σ (39 and 143 ppm): an eclipsing binary at 63.2730 d?) |
| 39.18941 d | 67.5 | 1.16 | 8.48 | 26 | unstable (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 37, 31.5σ; another planet's transit or a gap's edge?)) |
| 94.10062 d | 42.31 | 6.4 | 8.47 | 12 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 14, 12.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-509 b subtracted; 1,561,617 points over 5605.67 d, white noise 293.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.05098 d | 68.09 | 1.99 | 9.851 | 28 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 27, 19.2σ; another planet's transit or a gap's edge?)) |
| 94.1008 d | 42.37 | 6.4 | 8.583 | 15 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 14, 12.7σ; another planet's transit or a gap's edge?)) |
| 39.18913 d | 63.41 | 1.16 | 8.121 | 33 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 37, 34.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ) |
| 78.03463 d | 34.87 | 6.57 | 8.014 | 21 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 18, 13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (20 and 48 ppm): an eclipsing binary at 156.0693 d?) |
| 50.22619 d | 27.64 | 6.14 | 7.668 | 29 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 28, 13.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

