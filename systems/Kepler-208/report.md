# Kepler-208

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270781284 | 10 | 30 min, 2 min | 150,475 | 2458683 to 2460559 |
| Kepler | kplr007040629 | 24 | 29 min, 59 s | 612,286 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 6.271 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-208 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 268 | folded (SNR 33.6) | — | 0.01160 +0.00029 −0.00030 | 87.46 +0.95 −0.63 | 0.414 +0.081 −0.143 | 9.35 +0.38 −0.37 | 3.196 +0.085 −0.061 | 135 +7 −7 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 296 transits folded at one period: T0 2455693.01041 ± 0.00287, P 4.2286696 ± 0.0000288 d, 127 ppm in the fold.

Kepler fit: 137 of 273 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.835 +0.085 −0.076 g/cm³, every a/R★ from it): Rp/R★ 0.01243 +0.00073 −0.00072, i 88.81 +0.77 −1.03°, b 0.193 +0.163 −0.127, a/R★ 9.24 +0.30 −0.29.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 6141 m/s, mass < 53.69 M Jup (95%), e held.

![Kepler-208 b folded, Kepler](figures/Kepler-208_b_kepler_fold.svg)

## Kepler-208 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 22) | — | 0.01036 +0.00043 −0.00040 | 87.94 +0.53 −0.41 | 0.492 +0.080 −0.113 | 13.64 +0.57 −0.53 | 3.703 +0.143 −0.175 | 107 +9 −8 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 168 transits folded at one period: T0 2455697.50766 ± 0.00337, P 7.4666245 ± 0.0000597 d, 99.8 ppm in the fold.

Kepler fit: 79 of 158 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.835 +0.085 −0.076 g/cm³, every a/R★ from it): Rp/R★ 0.00984 +0.00088 −0.00094, i 88.51 +0.94 −0.92°, b 0.353 +0.208 −0.225, a/R★ 13.50 +0.44 −0.42.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 4866 m/s, mass < 51.48 M Jup (95%), e held.

![Kepler-208 c folded, Kepler](figures/Kepler-208_c_kepler_fold.svg)

## Kepler-208 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | folded (SNR 13.9) | — | 0.00846 +0.00043 −0.00042 | 88.61 +0.72 −0.47 | 0.430 +0.131 −0.217 | 17.77 +0.71 −0.74 | 4.336 +0.318 −0.288 | 72 +7 −7 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455690.98883 ± 0.00375, P 11.1317519 ± 0.0000992 d, 72.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.835 +0.085 −0.076 g/cm³, every a/R★ from it): Rp/R★ 0.00860 +0.00098 −0.00101, i 88.45 +0.84 −0.65°, b 0.482 +0.191 −0.259, a/R★ 17.62 +0.58 −0.55.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 6504 m/s, mass < 78.47 M Jup (95%), e held.

![Kepler-208 d folded, Kepler](figures/Kepler-208_d_kepler_fold.svg)

## Kepler-208 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.94) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 16.1) | — | 0.01155 +0.00041 −0.00040 | 88.14 +0.18 −0.14 | 0.736 +0.032 −0.044 | 22.76 +0.94 −0.86 | 3.796 +0.171 −0.155 | 133 +10 −9 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455692.95030 ± 0.00333, P 16.2595202 ± 0.000129 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.835 +0.085 −0.076 g/cm³, every a/R★ from it): Rp/R★ 0.00944 +0.00109 −0.00098, i 88.71 +0.66 −0.51°, b 0.509 +0.201 −0.255, a/R★ 22.68 +0.74 −0.71.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 7243 m/s, mass < 100 M Jup (95%), e held.

![Kepler-208 e folded, Kepler](figures/Kepler-208_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-208 b, Kepler-208 c, Kepler-208 d, Kepler-208 e subtracted; 149,907 points over 1875.84 d, white noise 6821 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.63466 d | 2878 | 2.26 | 6.884 | 7 | candidate |
| 47.04554 d | 2037 | 5.32 | 6.644 | 5 | alias |
| 83.1271 d | 4143 | 2.69 | 6.353 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 60.05408 d | 2484 | 3.13 | 6.176 | 5 | candidate |
| 79.49481 d | 4777 | 2.08 | 6.06 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-208 b, Kepler-208 c, Kepler-208 d, Kepler-208 e subtracted; 610,283 points over 1459.46 d, white noise 140.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.76402 d | 154.2 | 2.7 | 7.724 | 12 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 19.0; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (275 and 51 ppm): an eclipsing binary at 197.5280 d?) |
| 65.82838 d | 117.1 | 2.55 | 7.198 | 19 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 12.6) |
| 83.11213 d | 80.79 | 5.52 | 6.613 | 14 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (161 and 20 ppm): an eclipsing binary at 166.2243 d?) |
| 11.12944 d | 45.19 | 2.59 | 6.594 | 104 | residue |
| 80.8114 d | 95.71 | 3.95 | 6.366 | 14 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (49 and 154 ppm): an eclipsing binary at 161.6228 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-208 b, Kepler-208 c, Kepler-208 d, Kepler-208 e subtracted; 760,462 points over 5594.69 d, white noise 699.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.76026 d | 158.4 | 2.44 | 7.64 | 14 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 17.0; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (295 and 45 ppm): an eclipsing binary at 197.5205 d?) |
| 95.82217 d | 103.6 | 4.96 | 7.549 | 15 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 10.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (161 and 52 ppm): an eclipsing binary at 191.6443 d?) |
| 65.83186 d | 115.1 | 2.55 | 7.207 | 23 | candidate (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 11.3) |
| 11.12936 d | 46.84 | 2.59 | 6.922 | 128 | residue |
| 47.91075 d | 69.33 | 4.58 | 6.839 | 30 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 23, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (107 and 32 ppm): an eclipsing binary at 95.8215 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

