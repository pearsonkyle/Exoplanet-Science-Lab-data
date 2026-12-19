# Kepler-125

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273873718 | 8 | 2 min, 3 min | 136,045 | 2459420 to 2460559 |
| Kepler | kplr010489206 | 28 | 29 min, 59 s | 981,338 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 18.01 ppt. ZTF g: 2.891 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 3.261 d in 1 of 6 seasons (not reliable), rms beyond its errors 2.425 mmag (an upper bound).

## Kepler-125 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 4.98) | — | — | — | — | — | — | — | not run |
| Kepler | 229 | 226 | 2.82 | 0.04549 +0.00048 −0.00050 | 87.87 +0.28 −0.24 | 0.569 +0.042 −0.053 | 15.29 +0.61 −0.56 | 1.827 +0.014 −0.013 | 2069 +44 −45 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.98; 7.1 and above the same search at other phases are needed).

Kepler fit: 113 of 226 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 226 times over 3.9 yr; T0 2455803.650028 ± 0.000119, P 4.16438417 ± 1.4e-6 d; χ²ᵣ 1.028, scatter 3.681 min (median error 2.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -635 ± 220 ms/yr (ΔBIC -3.125).

![O − C of Kepler-125 b](figures/Kepler-125_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.830 +0.505 −0.452 g/cm³, every a/R★ from it): Rp/R★ 0.04597 +0.00079 −0.00084, i 87.78 +0.30 −0.27°, b 0.589 +0.046 −0.060, a/R★ 15.20 +0.64 −0.62.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 48740 m/s, mass < 354.5 M Jup (95%), e held.

![Kepler-125 b folded, Kepler](figures/Kepler-125_b_kepler_fold.svg)

## Kepler-125 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 12) | — | 0.01593 +0.00090 −0.00093 | 87.89 +0.28 −0.21 | 0.692 +0.052 −0.067 | 18.88 +0.80 −0.80 | 1.739 +0.109 −0.091 | 254 +29 −29 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455676.22287 ± 0.00147, P 5.7743834 ± 0.0000206 d, 209 ppm in the fold.

Kepler fit: 81 of 161 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.830 +0.505 −0.452 g/cm³, every a/R★ from it): Rp/R★ 0.01576 +0.00246 −0.00219, i 88.07 +1.29 −0.59°, b 0.644 +0.178 −0.430, a/R★ 18.90 +0.80 −0.77.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 42260 m/s, mass < 332.6 M Jup (95%), e held.

![Kepler-125 c folded, Kepler](figures/Kepler-125_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-125 b, Kepler-125 c subtracted; 135,430 points over 1139.22 d, white noise 18370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.45797 d | 12520 | 1.07 | 5.916 | 3 | candidate |
| 8.784749 d | 5522 | 0.696 | 5.827 | 23 | candidate |
| 3.289383 d | 3597 | 0.593 | 5.73 | 62 | alias |
| 1.263333 d | 4848 | 0.125 | 5.706 | 143 | candidate |
| 3.576048 d | 4293 | 0.473 | 5.63 | 53 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-125 b, Kepler-125 c subtracted; 978,818 points over 1426.42 d, white noise 1698 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.1497 d | 199.8 | 4.99 | 9.304 | 34 | threshold (inconsistent depths: χ²/dof 3.0; secondary eclipse at phase 0.275, 77% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 58.29632 d | 230.1 | 5.91 | 8.759 | 18 | alias (one transit deviates (epoch 13, 4.5σ; another planet's transit or a gap's edge?)) |
| 88.767 d | 482 | 2.54 | 7.881 | 9 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 11, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (698 and 303 ppm): an eclipsing binary at 177.5340 d?) |
| 74.85058 d | 366.3 | 3.1 | 7.431 | 11 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 13, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (586 and 190 ppm): an eclipsing binary at 149.7012 d?) |
| 14.57157 d | 107.7 | 4.74 | 6.831 | 67 | alias (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-125 b, Kepler-125 c subtracted; 1,114,248 points over 5594.7 d, white noise 1760 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.14959 d | 203.2 | 4.97 | 9.589 | 40 | threshold (inconsistent depths: χ²/dof 2.9; secondary eclipse at phase 0.276, 75% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 58.29865 d | 252.6 | 5.01 | 8.782 | 21 | alias (one transit deviates (epoch 13, 4.5σ; another planet's transit or a gap's edge?)) |
| 88.76827 d | 463.6 | 2.76 | 8.088 | 12 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 11, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (681 and 282 ppm): an eclipsing binary at 177.5365 d?) |
| 83.38695 d | 408.2 | 2.49 | 6.735 | 14 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 12.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (167 and 672 ppm): an eclipsing binary at 166.7739 d?) |
| 43.48943 d | 166.4 | 5.35 | 6.337 | 26 | alias (one transit deviates (epoch 25, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

