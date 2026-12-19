# Kepler-215

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271352188 | 9 | 30 min, 10 min, 2 min | 87,886 | 2458683 to 2460559 |
| Kepler | kplr008962094 | 33 | 29 min, 59 s | 1,034,044 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.718 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-215 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 35.5) | — | 0.01452 +0.00034 −0.00035 | 88.36 +0.22 −0.20 | 0.550 +0.049 −0.058 | 19.23 +0.64 −0.68 | 3.177 +0.059 −0.061 | 211 +10 −10 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455688.29589 ± 0.00275, P 9.3605807 ± 0.0000607 d, 199 ppm in the fold.

Kepler fit: 62 of 123 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.526 +0.157 −0.146 g/cm³, every a/R★ from it): Rp/R★ 0.01512 +0.00074 −0.00079, i 88.24 +0.28 −0.23°, b 0.586 +0.072 −0.084, a/R★ 19.19 +0.64 −0.63.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 11580 m/s, mass < 111.2 M Jup (95%), e held.

![Kepler-215 b folded, Kepler](figures/Kepler-215_b_kepler_fold.svg)

## Kepler-215 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 26.1) | — | 0.01358 +0.00030 −0.00031 | 88.82 +0.16 −0.15 | 0.530 +0.053 −0.057 | 25.92 +0.90 −0.94 | 3.732 +0.070 −0.063 | 184 +8 −8 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455682.44714 ± 0.00326, P 14.6672639 ± 0.000113 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.526 +0.157 −0.146 g/cm³, every a/R★ from it): Rp/R★ 0.01320 +0.00111 −0.00116, i 88.69 +0.43 −0.24°, b 0.589 +0.103 −0.188, a/R★ 25.89 +0.86 −0.86.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 9181 m/s, mass < 101.5 M Jup (95%), e held.

![Kepler-215 c folded, Kepler](figures/Kepler-215_c_kepler_fold.svg)

## Kepler-215 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | 35 | 6.81 | 0.02526 +0.00059 −0.00056 | 88.82 +0.05 −0.06 | 0.874 +0.011 −0.011 | 42.56 +1.43 −1.60 | 2.972 +0.051 −0.052 | 638 +30 −28 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 35 times over 3.9 yr; T0 2455654.087421 ± 0.000831, P 30.86440617 ± 7.0e-5 d; χ²ᵣ 1.314, scatter 9.703 min (median error 6.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 10120 ± 10300 ms/yr (ΔBIC 2.285).

![O − C of Kepler-215 d](figures/Kepler-215_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.526 +0.157 −0.146 g/cm³, every a/R★ from it): Rp/R★ 0.02553 +0.00081 −0.00084, i 88.83 +0.05 −0.06°, b 0.867 +0.013 −0.014, a/R★ 42.51 +1.41 −1.41.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 12430 m/s, mass < 186.7 M Jup (95%), e held.

![Kepler-215 d folded, Kepler](figures/Kepler-215_d_kepler_fold.svg)

## Kepler-215 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 19) | — | 0.01590 +0.00043 −0.00046 | 89.47 +0.04 −0.04 | 0.670 +0.032 −0.035 | 71.95 +2.49 −2.39 | 5.542 +0.093 −0.116 | 253 +14 −14 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455701.64336 ± 0.00491, P 68.1607463 ± 0.000788 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.526 +0.157 −0.146 g/cm³, every a/R★ from it): Rp/R★ 0.01637 +0.00073 −0.00067, i 89.42 +0.05 −0.05°, b 0.728 +0.045 −0.043, a/R★ 72.10 +2.40 −2.38.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 9359 m/s, mass < 184.6 M Jup (95%), e held.

![Kepler-215 e folded, Kepler](figures/Kepler-215_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-215 b, Kepler-215 c, Kepler-215 d, Kepler-215 e subtracted; 87,500 points over 1875.84 d, white noise 5530 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.48343 d | 396500 | 0.305 | 97.99 | 0 | residue (0 transits with data) |
| 99.3248 d | 395900 | 0.305 | 97.87 | 0 | residue (0 transits with data) |
| 96.96867 d | 387500 | 0.305 | 96.77 | 0 | residue (0 transits with data) |
| 87.1872 d | 188600 | 0.305 | 68.28 | 1 | residue (1 transit with data) |
| 88.18241 d | 173800 | 0.305 | 65.17 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-215 b, Kepler-215 c, Kepler-215 d, Kepler-215 e subtracted; 1,030,901 points over 1470.43 d, white noise 682.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.07385 d | 188.2 | 1.83 | 7.901 | 12 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (110 and 280 ppm): an eclipsing binary at 198.1477 d?) |
| 63.30049 d | 146.2 | 1.53 | 7.481 | 21 | unstable (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 23, 16.0σ; another planet's transit or a gap's edge?)) |
| 80.10847 d | 136.2 | 2.18 | 7.063 | 16 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 18, 12.4σ; another planet's transit or a gap's edge?)) |
| 17.35086 d | 69.33 | 1.48 | 6.22 | 67 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 84, 13.7σ; another planet's transit or a gap's edge?)) |
| 5.783563 d | 39.87 | 1.31 | 5.829 | 174 | alias (one transit deviates (epoch 254, 12.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-215 b, Kepler-215 c, Kepler-215 d, Kepler-215 e subtracted; 1,118,856 points over 5605.67 d, white noise 754.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.71145 d | 153.8 | 0.777 | 5.824 | 19 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 29, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 62.4357 d | 131.9 | 0.905 | 5.113 | 15 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 23, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (222 and 56 ppm): an eclipsing binary at 124.8714 d?) |
| 73.47524 d | 90.43 | 2.3 | 5.001 | 20 | alias |
| 20.97616 d | 62.42 | 1.28 | 4.98 | 61 | alias |
| 53.00911 d | 114.6 | 0.884 | 4.665 | 19 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 27, 17.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.1σ (196 and 46 ppm): an eclipsing binary at 106.0182 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

