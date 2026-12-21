# Kepler-130

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121603794 | 9 | 30 min, 2 min | 146,976 | 2458683 to 2460533 |
| Kepler | kplr005088536 | 29 | 29 min, 59 s | 844,981 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 5.65 d in 1 of 8 sectors (not reliable); 5-95 % range 2.707 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 25.6) | — | 0.00806 +0.00025 −0.00027 | 87.64 +0.29 −0.23 | 0.619 +0.044 −0.062 | 15.03 +0.53 −0.53 | 3.430 +0.115 −0.106 | 65 +4 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455690.94798 ± 0.00282, P 8.4574701 ± 0.0000562 d, 66.8 ppm in the fold.

Kepler fit: 68 of 136 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.909 +0.088 −0.073 g/cm³, every a/R★ from it): Rp/R★ 0.00827 +0.00061 −0.00056, i 87.87 +0.64 −0.38°, b 0.563 +0.092 −0.162, a/R★ 15.09 +0.47 −0.41.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 1112 m/s, mass < 10.44 M Jup (95%), e held.

![Kepler-130 b folded, Kepler](figures/Kepler-130_b_kepler_fold.svg)

## Kepler-130 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 6.93) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 39 | 2.97 | 0.02333 +0.00018 −0.00017 | 89.27 +0.13 −0.12 | 0.425 +0.054 −0.065 | 33.26 +1.00 −0.99 | 5.882 +0.019 −0.017 | 544 +8 −8 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**All missions on one line:** 39 times over 3.9 yr; T0 2455812.855804 ± 0.000381, P 27.50868090 ± 2.5e-5 d; χ²ᵣ 1.991, scatter 4.475 min (median error 2.97 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3838 ± 4700 ms/yr (ΔBIC 2.336).

![O − C of Kepler-130 c](figures/Kepler-130_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.909 +0.088 −0.073 g/cm³, every a/R★ from it): Rp/R★ 0.02306 +0.00021 −0.00023, i 89.25 +0.13 −0.11°, b 0.434 +0.050 −0.067, a/R★ 33.14 +1.04 −0.91.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1568 m/s, mass < 22.26 M Jup (95%), e held.

![Kepler-130 c folded, Kepler](figures/Kepler-130_c_kepler_fold.svg)

## Kepler-130 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.78) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | folded (SNR 11.9) | — | 0.01513 +0.00273 −0.00163 | 89.21 +0.03 −0.03 | 0.979 +0.006 −0.006 | 70.72 +2.63 −2.39 | 2.534 +0.163 −0.169 | 229 +90 −47 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455646.78607 ± 0.00168, P 87.5180568 ± 0.000345 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.909 +0.088 −0.073 g/cm³, every a/R★ from it): Rp/R★ 0.01416 +0.00127 −0.00098, i 89.22 +0.03 −0.02°, b 0.978 +0.005 −0.005, a/R★ 71.68 +2.24 −1.97.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1789 m/s, mass < 22.33 M Jup (95%), e held.

![Kepler-130 d folded, Kepler](figures/Kepler-130_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-130 b, Kepler-130 c, Kepler-130 d subtracted; 146,390 points over 1849.77 d, white noise 2561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.42101 d | 2401 | 1.73 | 10.11 | 4 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 20, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (1751 and 3741 ppm): an eclipsing binary at 108.8420 d?) |
| 88.43389 d | 2280 | 3.13 | 10.11 | 3 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 3.6σ; another planet's transit or a gap's edge?)) |
| 58.95593 d | 2280 | 3.13 | 10.11 | 3 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 18, 3.6σ; another planet's transit or a gap's edge?)) |
| 99.46291 d | 3791 | 3.68 | 10.11 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 83.41601 d | 3083 | 2.42 | 9.373 | 3 | unstable (single event: one transit carries 92% of the SNR²; odd/even depths differ by 4.5σ (3778 and 1175 ppm): an eclipsing binary at 166.8320 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-130 b, Kepler-130 c, Kepler-130 d subtracted; 841,576 points over 1470.43 d, white noise 287.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.47585 d | 172.5 | 0.82 | 10.76 | 7 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 8.5σ (325 and 50 ppm): an eclipsing binary at 188.9517 d?) |
| 95.38024 d | 173.2 | 0.835 | 10.06 | 8 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 26.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.0σ (313 and 69 ppm): an eclipsing binary at 190.7605 d?) |
| 74.46168 d | 144.1 | 0.905 | 9.993 | 8 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 19, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 5.9σ (234 and 67 ppm): an eclipsing binary at 148.9234 d?) |
| 32.29605 d | 61.23 | 1.42 | 8.625 | 39 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 14.7) |
| 73.44739 d | 70.23 | 2.59 | 8.616 | 18 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 30.6; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (35 and 106 ppm): an eclipsing binary at 146.8948 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-130 b, Kepler-130 c, Kepler-130 d subtracted; 988,345 points over 5579.6 d, white noise 298.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.15672 d | 41.97 | 7.37 | 8.342 | 17 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 13.5; odd/even depths differ by 5.4σ; odd/even depths differ by 5.2σ (75 and 21 ppm): an eclipsing binary at 178.3134 d?) |
| 75.58177 d | 38.92 | 5.92 | 7.424 | 19 | alias (inconsistent depths: χ²/dof 6.4) |
| 55.00541 d | 21.78 | 10.6 | 7.172 | 27 | residue |
| 44.51263 d | 25.55 | 7.29 | 7.145 | 32 | candidate (inconsistent depths: χ²/dof 3.3) |
| 99.58107 d | 36.41 | 7.07 | 6.805 | 16 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

