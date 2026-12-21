# Kepler-131

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121660708 | 9 | 30 min, 2 min | 145,453 | 2458683 to 2460533 |
| Kepler | kplr005695396 | 39 | 29 min, 59 s | 1,456,436 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.731 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-131 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 6.43) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | 74 | 2.86 | 0.02099 +0.00023 −0.00022 | 88.28 +0.09 −0.09 | 0.795 +0.015 −0.016 | 26.49 +0.86 −0.84 | 2.974 +0.020 −0.019 | 441 +10 −9 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.43; 7.1 and above the same search at other phases are needed).

Kepler fit: 37 of 74 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 74 times over 4.0 yr; T0 2455872.564947 ± 0.000245, P 16.09198612 ± 1.0e-5 d; χ²ᵣ 1.418, scatter 5.832 min (median error 2.86 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2003 ± 1650 ms/yr (ΔBIC 2.211).

![O − C of Kepler-131 b](figures/Kepler-131_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.414 +0.178 −0.150 g/cm³, every a/R★ from it): Rp/R★ 0.02097 +0.00031 −0.00030, i 88.31 +0.11 −0.10°, b 0.794 +0.017 −0.019, a/R★ 26.85 +1.08 −0.98.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 527.7 m/s, mass < 6.681 M Jup (95%), e held. The catalogue: K 3.95 m/s, 0.051 M Jup, e 0.

![Kepler-131 b folded, Kepler](figures/Kepler-131_b_kepler_fold.svg)

## Kepler-131 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 11) | — | 0.00657 +0.00041 −0.00034 | 89.37 +0.34 −0.27 | 0.400 +0.170 −0.212 | 36.64 +1.33 −1.27 | 4.935 +0.243 −0.500 | 43 +6 −4 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455676.37868 ± 0.00507, P 25.5174689 ± 0.000305 d, 39.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.414 +0.178 −0.150 g/cm³, every a/R★ from it): Rp/R★ 0.00835 +0.00122 −0.00104, i 88.97 +0.44 −0.27°, b 0.658 +0.170 −0.276, a/R★ 36.51 +1.48 −1.33.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1034 m/s, mass < 15.46 M Jup (95%), e held. The catalogue: K 3.58 m/s, 0.026 M Jup, e 0.

![Kepler-131 c folded, Kepler](figures/Kepler-131_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-131 b, Kepler-131 c subtracted; 144,845 points over 1849.75 d, white noise 1848 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.33645 d | 1192 | 2.75 | 7.378 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 95.89157 d | 1340 | 1.97 | 6.959 | 3 | alias (single event: one transit carries 81% of the SNR²) |
| 76.6588 d | 1424 | 2.1 | 6.924 | 2 | alias (single event: one transit carries 90% of the SNR²) |
| 75.83339 d | 962.2 | 2.33 | 6.687 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 92.69329 d | 1446 | 1.29 | 6.333 | 2 | candidate (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-131 b, Kepler-131 c subtracted; 1,450,893 points over 1470.43 d, white noise 245.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.75. Listed: 92.71589 d (104.7 ppm, SNR 15.86, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71589 d | 104.7 | 5.18 | 15.86 | 14 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 125.5; odd/even depths differ by 13.3σ; odd/even depths differ by 12.7σ (185 and 17 ppm): an eclipsing binary at 185.4318 d?) |
| 61.97873 d | 90.59 | 5.33 | 15.38 | 18 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 67.5; odd/even depths differ by 11.4σ; odd/even depths differ by 11.4σ (155 and 21 ppm): an eclipsing binary at 123.9575 d?) |
| 68.80411 d | 64.39 | 8.98 | 14.87 | 18 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 75.7; odd/even depths differ by 3.1σ; odd/even transits offset by 148.9 min (4.9σ): an eccentric eclipsing binary at 137.6082 d?) |
| 52.98146 d | 61.63 | 6 | 13.58 | 27 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 73.7; odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (76 and 48 ppm): an eclipsing binary at 105.9629 d?) |
| 30.98958 d | 55.27 | 4.88 | 12.44 | 37 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 35.1; odd/even depths differ by 8.9σ; odd/even depths differ by 8.9σ (94 and 15 ppm): an eclipsing binary at 61.9792 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-131 b, Kepler-131 c subtracted; 1,596,234 points over 5579.6 d, white noise 247 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.19. Listed: 92.71752 d (105.2 ppm, SNR 17.24, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71752 d | 105.2 | 5.17 | 17.24 | 16 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 128.5; odd/even depths differ by 14.9σ; odd/even depths differ by 13.8σ (188 and 19 ppm): an eclipsing binary at 185.4350 d?) |
| 68.80065 d | 74.07 | 7.04 | 16.09 | 22 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 73.3; odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (61 and 92 ppm): an eclipsing binary at 137.6013 d?) |
| 61.82064 d | 75.42 | 6.28 | 15.63 | 23 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 94.8; odd/even depths differ by 13.8σ; odd/even depths differ by 13.8σ (141 and 8 ppm): an eclipsing binary at 123.6413 d?) |
| 52.98236 d | 62.05 | 5.93 | 14.64 | 29 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 79.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (76 and 50 ppm): an eclipsing binary at 105.9647 d?) |
| 51.60499 d | 55.2 | 8.16 | 13.94 | 28 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 58.7; odd/even depths differ by 13.9σ; odd/even depths differ by 13.9σ (8 and 119 ppm): an eclipsing binary at 103.2100 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

