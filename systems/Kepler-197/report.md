# Kepler-197

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27397848 | 12 | 30 min, 2 min, 3 min | 170,179 | 2458683 to 2460584 |
| Kepler | kplr012068975 | 37 | 29 min, 59 s | 1,289,845 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.447 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-197 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 227 | folded (SNR 36.1) | — | 0.00841 +0.00022 −0.00022 | 88.64 +0.70 −0.62 | 0.270 +0.112 −0.136 | 11.36 +0.30 −0.35 | 3.652 +0.058 −0.061 | 71 +4 −4 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 245 transits folded at one period: T0 2455693.18916 ± 0.00336, P 5.5993209 ± 0.0000446 d, 69.2 ppm in the fold.

Kepler fit: 76 of 227 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.867 +0.077 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.00739 +0.00068 −0.00064, i 88.62 +0.92 −1.10°, b 0.274 +0.212 −0.182, a/R★ 11.28 +0.32 −0.31.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1331 m/s, mass < 10.74 M Jup (95%), e held.

![Kepler-197 b folded, Kepler](figures/Kepler-197_b_kepler_fold.svg)

## Kepler-197 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 36.4) | — | 0.00956 +0.00021 −0.00021 | 88.59 +0.28 −0.27 | 0.421 +0.064 −0.076 | 17.03 +0.55 −0.54 | 4.261 +0.054 −0.065 | 91 +4 −4 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 133 transits folded at one period: T0 2455690.14706 ± 0.00395, P 10.3497277 ± 0.0000971 d, 88.5 ppm in the fold.

Kepler fit: 61 of 121 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.867 +0.077 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.00834 +0.00061 −0.00050, i 88.79 +0.64 −0.48°, b 0.359 +0.135 −0.190, a/R★ 17.00 +0.49 −0.47.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1199 m/s, mass < 11.8 M Jup (95%), e held.

![Kepler-197 c folded, Kepler](figures/Kepler-197_c_kepler_fold.svg)

## Kepler-197 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 29.7) | — | 0.00868 +0.00024 −0.00026 | 89.27 +0.40 −0.30 | 0.285 +0.110 −0.153 | 22.51 +0.64 −0.70 | 5.123 +0.121 −0.088 | 75 +4 −4 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455686.60809 ± 0.00485, P 15.6775974 ± 0.000181 d, 76.1 ppm in the fold.

Kepler fit: 40 of 79 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.867 +0.077 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.00849 +0.00058 −0.00063, i 89.15 +0.52 −0.37°, b 0.333 +0.139 −0.201, a/R★ 22.42 +0.64 −0.62.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1098 m/s, mass < 12.45 M Jup (95%), e held.

![Kepler-197 d folded, Kepler](figures/Kepler-197_d_kepler_fold.svg)

## Kepler-197 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 14.7) | — | 0.00629 +0.00031 −0.00032 | 89.74 +0.18 −0.25 | 0.137 +0.133 −0.096 | 29.98 +0.89 −0.79 | 6.367 +0.201 −0.255 | 40 +4 −4 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455693.29067 ± 0.0059, P 25.2100109 ± 0.000353 d, 41 ppm in the fold.

Kepler fit: 26 of 51 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.867 +0.077 −0.070 g/cm³, every a/R★ from it): Rp/R★ 0.00596 +0.00126 −0.00138, i 89.02 +0.70 −0.76°, b 0.523 +0.417 −0.373, a/R★ 30.77 +0.88 −0.86.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1416 m/s, mass < 17.37 M Jup (95%), e held.

![Kepler-197 e folded, Kepler](figures/Kepler-197_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-197 b, Kepler-197 c, Kepler-197 d, Kepler-197 e subtracted; 169,402 points over 1900.97 d, white noise 2467 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.0613 d | 1417 | 2.19 | 7.031 | 4 | candidate |
| 5.119116 d | 316.9 | 2.18 | 6.225 | 58 | alias |
| 96.17502 d | 2152 | 1.71 | 6.163 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 59.85522 d | 1521 | 1.41 | 6.147 | 4 | candidate |
| 89.00387 d | 1042 | 3.36 | 5.398 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-197 b, Kepler-197 c, Kepler-197 d, Kepler-197 e subtracted; 1,285,015 points over 1459.46 d, white noise 325.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.55096 d | 86.36 | 6.94 | 16.75 | 14 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 40.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.3σ (120 and 32 ppm): an eclipsing binary at 179.1019 d?) |
| 92.32754 d | 101 | 6.34 | 15.9 | 11 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 38.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.8σ; odd/even depths differ by 12.5σ (178 and 14 ppm): an eclipsing binary at 184.6551 d?) |
| 55.48969 d | 63.62 | 6.94 | 14.83 | 20 | residue (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 100.3; odd/even depths differ by 11.0σ; odd/even depths differ by 11.0σ (25 and 122 ppm): an eclipsing binary at 110.9794 d?) |
| 57.92504 d | 57.11 | 6.93 | 13.81 | 22 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 41.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 10.3σ (22 and 109 ppm): an eclipsing binary at 115.8501 d?) |
| 46.22174 d | 59.37 | 5.84 | 13.05 | 23 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 22, 40.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 9.6σ (18 and 106 ppm): an eclipsing binary at 92.4435 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-197 b, Kepler-197 c, Kepler-197 d, Kepler-197 e subtracted; 1,454,793 points over 5619.82 d, white noise 331.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.55313 d | 88.53 | 7.54 | 18.14 | 18 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 131.5; odd/even depths differ by 9.3σ; odd/even depths differ by 9.1σ (124 and 32 ppm): an eclipsing binary at 179.1063 d?) |
| 92.44049 d | 111.9 | 6.37 | 17.8 | 15 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 42.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.7σ; odd/even depths differ by 15.4σ (211 and 17 ppm): an eclipsing binary at 184.8810 d?) |
| 90.9389 d | 101.8 | 6.98 | 17.53 | 14 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 43.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.1σ (137 and 21 ppm): an eclipsing binary at 181.8778 d?) |
| 76.98817 d | 82.27 | 8.5 | 16.99 | 16 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 44.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 17.6σ (191 and 15 ppm): an eclipsing binary at 153.9763 d?) |
| 55.48797 d | 66.42 | 6.94 | 15.56 | 26 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 86.9; odd/even depths differ by 12.0σ; odd/even depths differ by 12.2σ (26 and 132 ppm): an eclipsing binary at 110.9759 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

