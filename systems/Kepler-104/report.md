# Kepler-104

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158553540 | 10 | 30 min, 10 min, 2 min | 101,486 | 2458683 to 2460559 |
| Kepler | kplr006678383 | 42 | 29 min, 59 s | 1,617,839 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 4.053 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-104 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | 99 | 3.57 | 0.02012 +0.00017 −0.00019 | 89.47 +0.34 −0.37 | 0.178 +0.115 −0.112 | 19.10 +0.27 −0.53 | 4.592 +0.026 −0.024 | 405 +7 −8 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler fit: 33 of 99 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 99 times over 4.0 yr; T0 2455656.266601 ± 0.000245, P 11.42755605 ± 7.2e-6 d; χ²ᵣ 1.124, scatter 4.261 min (median error 3.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1409 ± 1220 ms/yr (ΔBIC 3.104).

![O − C of Kepler-104 b](figures/Kepler-104_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.051 +0.050 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.02038 +0.00036 −0.00036, i 89.61 +0.28 −0.33°, b 0.131 +0.108 −0.093, a/R★ 19.36 +0.31 −0.38.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1495 m/s, mass < 14.63 M Jup (95%), e held. The catalogue: K 3.22816 m/s, 0.062 M Jup, e 0.

![Kepler-104 b folded, Kepler](figures/Kepler-104_b_kepler_fold.svg)

## Kepler-104 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | 46 | 4.05 | 0.01965 +0.00020 −0.00016 | 89.59 +0.27 −0.23 | 0.228 +0.114 −0.147 | 31.59 +0.69 −1.12 | 5.692 +0.021 −0.019 | 386 +8 −6 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 44 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 4.0 yr; T0 2455652.096042 ± 0.000752, P 23.66834740 ± 4.5e-5 d; χ²ᵣ 3.43, scatter 10.24 min (median error 4.05 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9649 ± 7540 ms/yr (ΔBIC -1.787).

![O − C of Kepler-104 c](figures/Kepler-104_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.051 +0.050 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.01920 +0.00030 −0.00028, i 89.59 +0.18 −0.15°, b 0.226 +0.080 −0.100, a/R★ 31.45 +0.50 −0.62.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 3307 m/s, mass < 42.34 M Jup (95%), e held. The catalogue: K 1.81894 m/s, 0.02247458 M Jup, e 0.

![Kepler-104 c folded, Kepler](figures/Kepler-104_c_kepler_fold.svg)

## Kepler-104 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 22 | 3.7 | 0.02252 +0.00022 −0.00022 | 89.69 +0.17 −0.11 | 0.286 +0.090 −0.153 | 52.97 +1.79 −1.69 | 7.328 +0.029 −0.029 | 507 +10 −10 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 22 times over 3.5 yr; T0 2455776.908384 ± 0.000588, P 51.75518673 ± 8.2e-5 d; χ²ᵣ 1.381, scatter 4.488 min (median error 3.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -26740 ± 14800 ms/yr (ΔBIC -1.404).

![O − C of Kepler-104 d](figures/Kepler-104_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.051 +0.050 −0.061 g/cm³, every a/R★ from it): Rp/R★ 0.02242 +0.00023 −0.00026, i 89.67 +0.07 −0.07°, b 0.300 +0.058 −0.058, a/R★ 52.99 +0.84 −1.04.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 3140 m/s, mass < 52.42 M Jup (95%), e held. The catalogue: K 1.08689 m/s, 0.01743092 M Jup, e 0.

![Kepler-104 d folded, Kepler](figures/Kepler-104_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-104 b, Kepler-104 c, Kepler-104 d subtracted; 100,939 points over 1875.84 d, white noise 2573 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.99182 d | 2696 | 2.19 | 7.582 | 4 | candidate |
| 86.11981 d | 1287 | 7.23 | 6.82 | 4 | candidate |
| 96.52765 d | 1539 | 7.23 | 6.468 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 14.47102 d | 627.8 | 6.93 | 6.063 | 16 | candidate |
| 8.054438 d | 1200 | 0.72 | 5.538 | 29 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-104 b, Kepler-104 c, Kepler-104 d subtracted; 1,613,245 points over 1470.43 d, white noise 431.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 88.34592 d (70.31 ppm, SNR 10.18, 10 transits); 76.16254 d (53.37 ppm, SNR 9.405, 15 transits); 93.69147 d (97.08 ppm, SNR 9.206, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.34592 d | 70.31 | 8.46 | 10.18 | 10 | threshold (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 42.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (39 and 104 ppm): an eclipsing binary at 176.6918 d?) |
| 76.16254 d | 53.37 | 8.05 | 9.405 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (83 and 29 ppm): an eclipsing binary at 152.3251 d?) |
| 93.69147 d | 97.08 | 2.98 | 9.206 | 13 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 27.7; odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (196 and 20 ppm): an eclipsing binary at 187.3829 d?) |
| 71.28795 d | 45.46 | 9.28 | 8.864 | 16 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 12, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (25 and 64 ppm): an eclipsing binary at 142.5759 d?) |
| 53.41565 d | 40.14 | 7.76 | 8.019 | 20 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 17, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.4σ (61 and 17 ppm): an eclipsing binary at 106.8313 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-104 b, Kepler-104 c, Kepler-104 d subtracted; 1,714,184 points over 5605.67 d, white noise 434.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.34486 d | 73.97 | 7.78 | 10.22 | 15 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 10, 18.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (41 and 108 ppm): an eclipsing binary at 176.6897 d?) |
| 76.16251 d | 53.61 | 8.05 | 9.454 | 19 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (82 and 29 ppm): an eclipsing binary at 152.3250 d?) |
| 93.68877 d | 91.96 | 3.54 | 9.379 | 16 | residue (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 23.9; odd/even depths differ by 8.5σ; odd/even depths differ by 8.4σ (185 and 19 ppm): an eclipsing binary at 187.3775 d?) |
| 99.80764 d | 58.65 | 10.4 | 9.076 | 12 | residue (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 34.2; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (109 and 34 ppm): an eclipsing binary at 199.6153 d?) |
| 71.28657 d | 45.97 | 9.28 | 8.966 | 19 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (25 and 64 ppm): an eclipsing binary at 142.5731 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

