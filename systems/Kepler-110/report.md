# Kepler-110

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26751563 | 9 | 30 min, 10 min, 2 min | 81,358 | 2458683 to 2460559 |
| Kepler | kplr011086270 | 32 | 29 min, 59 s | 1,038,207 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.874 ppt. ZTF g: 11.81 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 9.056 mmag (an upper bound).

## Kepler-110 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 51) | — | 0.01568 +0.00021 −0.00026 | 87.76 +0.15 −0.17 | 0.722 +0.025 −0.024 | 18.45 +0.63 −0.69 | 3.759 +0.030 −0.029 | 246 +7 −8 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 101 transits folded at one period: T0 2455693.51623 ± 0.00334, P 12.6910588 ± 0.0000999 d, 208 ppm in the fold.

Kepler fit: 48 of 96 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.718 +0.084 −0.081 g/cm³, every a/R★ from it): Rp/R★ 0.01561 +0.00044 −0.00042, i 87.76 +0.17 −0.17°, b 0.714 +0.029 −0.031, a/R★ 18.28 +0.69 −0.72.

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 4556 m/s, mass < 54.43 M Jup (95%), e held.

![Kepler-110 b folded, Kepler](figures/Kepler-110_b_kepler_fold.svg)

## Kepler-110 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | 38 | 7.92 | 0.01901 +0.00026 −0.00023 | 88.70 +0.08 −0.08 | 0.763 +0.021 −0.021 | 33.59 +1.25 −1.16 | 4.870 +0.058 −0.054 | 361 +10 −9 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 38 times over 3.6 yr; T0 2455578.496379 ± 0.000980, P 31.71988972 ± 9.4e-5 d; χ²ᵣ 1.353, scatter 10.96 min (median error 7.92 min). No flag.

No period stands out in the O − C.

Period change (not significant): 11490 ± 18700 ms/yr (ΔBIC 3.126).

![O − C of Kepler-110 c](figures/Kepler-110_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.718 +0.084 −0.081 g/cm³, every a/R★ from it): Rp/R★ 0.01929 +0.00031 −0.00029, i 88.71 +0.09 −0.09°, b 0.755 +0.022 −0.025, a/R★ 33.67 +1.27 −1.32.

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 2045 m/s, mass < 31.79 M Jup (95%), e held.

![Kepler-110 c folded, Kepler](figures/Kepler-110_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-110 b, Kepler-110 c subtracted; 80,899 points over 1875.84 d, white noise 3257 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.01067 d | 359000 | 0.491 | 95.96 | 0 | undersampled (0 transits with data) |
| 70.4498 d | 384300 | 0.633 | 95.79 | 0 | undersampled (0 transits with data) |
| 88.3685 d | 332200 | 0.499 | 95.73 | 0 | undersampled (0 transits with data) |
| 44.30553 d | 442100 | 0.453 | 95.62 | 0 | undersampled (0 transits with data) |
| 89.62925 d | 151600 | 0.317 | 63.15 | 0 | undersampled (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-110 b, Kepler-110 c subtracted; 1,035,471 points over 1470.43 d, white noise 484.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.89303 d | 125.8 | 1.84 | 8.189 | 14 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 13, 10.2σ; another planet's transit or a gap's edge?)) |
| 84.37721 d | 78.83 | 3.8 | 7.739 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 15.1σ; another planet's transit or a gap's edge?)) |
| 54.30693 d | 107.7 | 1.39 | 7.658 | 22 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 27.4; odd/even depths differ by 5.9σ; odd/even depths differ by 5.3σ (187 and 39 ppm): an eclipsing binary at 108.6139 d?) |
| 62.18494 d | 65.73 | 3.87 | 7.202 | 18 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 20, 14.8σ; another planet's transit or a gap's edge?)) |
| 42.18802 d | 40.91 | 5.69 | 6.866 | 28 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 29, 17.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (62 and 18 ppm): an eclipsing binary at 84.3760 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-110 b, Kepler-110 c subtracted; 1,116,370 points over 5605.67 d, white noise 490 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.45097 d | 67.13 | 2.79 | 5.673 | 17 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 17, 13.7σ; another planet's transit or a gap's edge?)) |
| 24.66553 d | 52.5 | 1.19 | 5.043 | 44 | alias |
| 28.83404 d | 30.22 | 3.49 | 4.859 | 51 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 43, 14.3σ; another planet's transit or a gap's edge?)) |
| 31.33227 d | 45.51 | 1.59 | 4.505 | 39 | residue |
| 23.88349 d | 31.38 | 2.37 | 4.466 | 58 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

