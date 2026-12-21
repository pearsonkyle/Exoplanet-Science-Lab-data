# Kepler-367

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28159518 | 11 | 30 min, 2 min | 162,071 | 2458683 to 2460584 |
| Kepler | kplr011774991 | 26 | 29 min, 59 s | 634,091 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 7.146 d in 1 of 9 sectors (not reliable); 5-95 % range 4.282 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 17.8) | — | 0.01202 +0.00039 −0.00041 | 89.63 +0.12 −0.09 | 0.403 +0.081 −0.128 | 61.88 +2.06 −2.11 | 4.336 +0.121 −0.117 | 144 +10 −10 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455692.60131 ± 0.00354, P 37.8147707 ± 0.000315 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.939 +0.048 −0.034 g/cm³, every a/R★ from it): Rp/R★ 0.01353 +0.00053 −0.00072, i 89.19 +0.11 −0.03°, b 0.749 +0.024 −0.101, a/R★ 52.73 +0.43 −0.31. Kepler-367 b and Kepler-367 c alone give stellar densities 3.7σ apart (3.13 and 1.94 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 2628 m/s, mass < 37.14 M Jup (95%), e held.

![Kepler-367 b folded, Kepler](figures/Kepler-367_b_kepler_fold.svg)

## Kepler-367 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 17 | 21.9 | 0.01911 +0.00033 −0.00035 | 89.97 +0.02 −0.03 | 0.038 +0.039 −0.026 | 66.49 +0.55 −0.43 | 6.265 +0.044 −0.053 | 365 +13 −13 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.8 yr; T0 2455754.257062 ± 0.033200, P 53.58042697 ± 4.0e-3 d; χ²ᵣ 86.13, scatter 186.8 min (median error 21.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -156100 ± 773000 ms/yr (ΔBIC -0.6779).

![O − C of Kepler-367 c](figures/Kepler-367_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.939 +0.048 −0.034 g/cm³, every a/R★ from it): Rp/R★ 0.01914 +0.00038 −0.00035, i 89.97 +0.02 −0.03°, b 0.036 +0.035 −0.024, a/R★ 66.52 +0.54 −0.40. Kepler-367 b and Kepler-367 c alone give stellar densities 3.7σ apart (3.13 and 1.94 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1453 m/s, mass < 22.94 M Jup (95%), e held.

![Kepler-367 c folded, Kepler](figures/Kepler-367_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-367 b, Kepler-367 c subtracted; 161,378 points over 1900.97 d, white noise 3536 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Listed: 67.40952 d (3875 ppm, SNR 9.202, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.40952 d | 3875 | 3.56 | 9.202 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?)) |
| 82.03239 d | 3533 | 1.41 | 7.92 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 6.6σ; another planet's transit or a gap's edge?)) |
| 98.74094 d | 6498 | 1.3 | 7.803 | 3 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.5σ (2336 and 11698 ppm): an eclipsing binary at 197.4819 d?) |
| 94.06771 d | 3797 | 1.67 | 7.521 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?)) |
| 75.25417 d | 3796 | 1.67 | 7.518 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (2059 and 11143 ppm): an eclipsing binary at 150.5083 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-367 b, Kepler-367 c subtracted; 631,458 points over 1470.43 d, white noise 121.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.08. Listed: 94.54125 d (187.6 ppm, SNR 21.05, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.54125 d | 187.6 | 8.37 | 21.05 | 13 | threshold (inconsistent depths: χ²/dof 33.2; odd/even depths differ by 13.3σ; odd/even depths differ by 13.3σ (288 and 47 ppm): an eclipsing binary at 189.0825 d?; secondary eclipse at phase 0.395, 57% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 83.2735 d | 142.5 | 8.72 | 17.25 | 14 | threshold (inconsistent depths: χ²/dof 47.9; odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (223 and 89 ppm): an eclipsing binary at 166.5470 d?) |
| 54.61948 d | 115.2 | 6.97 | 15.45 | 21 | residue (inconsistent depths: χ²/dof 48.3; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (141 and 83 ppm): an eclipsing binary at 109.2390 d?) |
| 63.02735 d | 117 | 7.97 | 15.25 | 18 | alias (inconsistent depths: χ²/dof 33.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (146 and 93 ppm): an eclipsing binary at 126.0547 d?; secondary eclipse at phase 0.594, 68% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 47.27052 d | 92.51 | 7.84 | 14.8 | 27 | alias (inconsistent depths: χ²/dof 24.1; odd/even depths differ by 14.6σ; odd/even depths differ by 14.6σ (11 and 192 ppm): an eclipsing binary at 94.5410 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-367 b, Kepler-367 c subtracted; 792,612 points over 5630.8 d, white noise 572.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.45. Listed: 94.54151 d (189.5 ppm, SNR 21.3, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.54151 d | 189.5 | 8.37 | 21.3 | 16 | threshold (inconsistent depths: χ²/dof 26.2; odd/even depths differ by 13.5σ; odd/even depths differ by 13.5σ (291 and 47 ppm): an eclipsing binary at 189.0830 d?; secondary eclipse at phase 0.395, 58% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 83.27421 d | 140.1 | 8.72 | 17.01 | 18 | threshold (inconsistent depths: χ²/dof 36.1; odd/even depths differ by 8.0σ; odd/even depths differ by 8.2σ (225 and 86 ppm): an eclipsing binary at 166.5484 d?) |
| 63.02748 d | 119.6 | 7.95 | 15.57 | 22 | alias (inconsistent depths: χ²/dof 27.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (147 and 97 ppm): an eclipsing binary at 126.0550 d?; secondary eclipse at phase 0.593, 67% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 54.61939 d | 113.8 | 6.97 | 15.38 | 25 | residue (inconsistent depths: χ²/dof 40.5; odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (140 and 82 ppm): an eclipsing binary at 109.2388 d?) |
| 47.27067 d | 89.92 | 8.47 | 14.99 | 35 | alias (inconsistent depths: χ²/dof 18.6; odd/even depths differ by 15.1σ; odd/even depths differ by 14.7σ (12 and 188 ppm): an eclipsing binary at 94.5413 d?; secondary eclipse at phase 0.793, 59% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

