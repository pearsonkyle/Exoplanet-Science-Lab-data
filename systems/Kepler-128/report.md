# Kepler-128

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123490545 | 9 | 30 min, 2 min | 117,752 | 2458683 to 2460533 |
| Kepler | kplr008077137 | 40 | 59 s, 29 min | 1,428,465 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.6 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-128 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 15.7) | — | 0.00796 +0.00053 −0.00049 | 87.17 +0.24 −0.22 | 0.808 +0.035 −0.056 | 16.25 +0.62 −0.60 | 4.274 +0.458 −0.312 | 63 +9 −8 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455687.99304 ± 0.00356, P 15.0897296 ± 0.000127 d, 52.1 ppm in the fold.

Kepler fit: 43 of 85 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.357 +0.043 −0.038 g/cm³, every a/R★ from it): Rp/R★ 0.00620 +0.00111 −0.00099, i 87.66 +1.39 −0.58°, b 0.663 +0.159 −0.392, a/R★ 16.26 +0.63 −0.59.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1158 m/s, mass < 15.94 M Jup (95%), e held.

![Kepler-128 b folded, Kepler](figures/Kepler-128_b_kepler_fold.svg)

## Kepler-128 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 12.6) | — | 0.00631 +0.00048 −0.00042 | 88.95 +0.61 −0.55 | 0.394 +0.194 −0.226 | 21.42 +0.79 −0.80 | 7.518 +0.499 −0.864 | 40 +6 −5 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455693.25993 ± 0.00489, P 22.8032856 ± 0.000262 d, 42.4 ppm in the fold.

Kepler fit: 29 of 58 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.357 +0.043 −0.038 g/cm³, every a/R★ from it): Rp/R★ 0.00657 +0.00108 −0.00087, i 88.42 +0.96 −0.56°, b 0.596 +0.203 −0.356, a/R★ 21.41 +0.84 −0.78.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 797.9 m/s, mass < 12.9 M Jup (95%), e held.

![Kepler-128 c folded, Kepler](figures/Kepler-128_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-128 b, Kepler-128 c subtracted; 117,219 points over 1849.75 d, white noise 1641 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.14559 d | 2028 | 4.6 | 14.83 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?)) |
| 93.49832 d | 1736 | 3.88 | 12.85 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 11, 4.8σ; another planet's transit or a gap's edge?)) |
| 67.9981 d | 1739 | 3.88 | 12.84 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 15, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 7.6σ (3066 and 855 ppm): an eclipsing binary at 135.9962 d?) |
| 91.51359 d | 2070 | 3.03 | 12.69 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, -5.0σ; another planet's transit or a gap's edge?)) |
| 95.19107 d | 1298 | 4.13 | 12.64 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 6.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-128 b, Kepler-128 c subtracted; 1,423,446 points over 1470.44 d, white noise 240.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.72163 d | 31.56 | 7.69 | 6.876 | 25 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 13, 8.5σ; another planet's transit or a gap's edge?)) |
| 80.31291 d | 48.1 | 5.25 | 6.761 | 14 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 8, 6.7σ; another planet's transit or a gap's edge?)) |
| 15.08467 d | 20.04 | 4.69 | 6.654 | 83 | residue (inconsistent depths: χ²/dof 1.9) |
| 30.16463 d | 24.72 | 5.7 | 6.393 | 42 | residue |
| 12.07301 d | 18.65 | 3.55 | 6.075 | 105 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-128 b, Kepler-128 c subtracted; 1,541,346 points over 5579.61 d, white noise 243.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.7212 d | 37.09 | 6.03 | 7.842 | 27 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 13, 9.6σ; another planet's transit or a gap's edge?)) |
| 52.6418 d | 19.36 | 12.6 | 6.55 | 31 | candidate (one transit deviates (epoch 19, 4.2σ; another planet's transit or a gap's edge?)) |
| 28.29592 d | 16.79 | 9.43 | 6.423 | 52 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 4.6) |
| 30.96358 d | 18.88 | 8.94 | 6.35 | 45 | alias |
| 46.35672 d | 27.58 | 5.12 | 5.953 | 32 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

