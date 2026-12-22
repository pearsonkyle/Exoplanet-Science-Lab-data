# Kepler-339

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26817284 | 4 | 2 min | 67,348 | 2460313 to 2460559 |
| Kepler | kplr010978763 | 27 | 29 min, 59 s | 680,367 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 14.9 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.987 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-339 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 255 | folded (SNR 28) | — | 0.01463 +0.00046 −0.00049 | 89.32 +0.47 −0.59 | 0.174 +0.145 −0.120 | 14.61 +0.39 −0.39 | 2.582 +0.075 −0.079 | 214 +14 −14 | ok, 128 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 272 transits folded at one period: T0 2455694.40342 ± 0.00222, P 4.9776198 ± 0.0000262 d, 231 ppm in the fold.

Kepler fit: 128 of 255 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.310 +0.246 −0.201 g/cm³, every a/R★ from it): Rp/R★ 0.01333 +0.00099 −0.00100, i 89.24 +0.52 −0.79°, b 0.193 +0.198 −0.134, a/R★ 14.46 +0.50 −0.43.

**Velocities:** no velocities.

![Kepler-339 b folded, Kepler](figures/Kepler-339_b_kepler_fold.svg)

## Kepler-339 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 13.9) | — | 0.01159 +0.00061 −0.00059 | 89.46 +0.38 −0.51 | 0.172 +0.158 −0.122 | 18.30 +0.59 −0.54 | 2.879 +0.094 −0.102 | 134 +15 −13 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455692.32184 ± 0.00265, P 6.9880462 ± 0.0000439 d, 125 ppm in the fold.

Kepler fit: 87 of 174 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.310 +0.246 −0.201 g/cm³, every a/R★ from it): Rp/R★ 0.01228 +0.00116 −0.00127, i 89.20 +0.52 −0.67°, b 0.255 +0.207 −0.168, a/R★ 18.13 +0.62 −0.54.

**Velocities:** no velocities.

![Kepler-339 c folded, Kepler](figures/Kepler-339_c_kepler_fold.svg)

## Kepler-339 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 13.7) | — | 0.01219 +0.00047 −0.00048 | 89.53 +0.33 −0.35 | 0.200 +0.146 −0.140 | 24.24 +0.75 −0.70 | 3.272 +0.100 −0.105 | 149 +12 −12 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455697.87506 ± 0.00296, P 10.5583431 ± 0.0000742 d, 143 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.310 +0.246 −0.201 g/cm³, every a/R★ from it): Rp/R★ 0.01237 +0.00185 −0.00162, i 88.57 +0.74 −0.47°, b 0.598 +0.190 −0.306, a/R★ 23.88 +0.82 −0.72.

**Velocities:** no velocities.

![Kepler-339 d folded, Kepler](figures/Kepler-339_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-339 b, Kepler-339 c, Kepler-339 d subtracted; 66,959 points over 246.343 d, white noise 14250 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.6207 d | 13110 | 1.01 | 7.644 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 15.823 d | 11230 | 0.957 | 6.293 | 3 | residue (single event: one transit carries 70% of the SNR²) |
| 27.29073 d | 8603 | 1.36 | 5.757 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 3.716875 d | 3467 | 0.788 | 5.501 | 28 | alias |
| 11.01588 d | 6037 | 0.771 | 5.098 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-339 b, Kepler-339 c, Kepler-339 d subtracted; 678,138 points over 1459.46 d, white noise 240.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.82566 d | 229.1 | 7.88 | 12.11 | 14 | threshold (inconsistent depths: χ²/dof 9.8) |
| 84.44723 d | 250.5 | 6.61 | 10.91 | 14 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 18.2; odd/even depths differ by 4.7σ; odd/even depths differ by 5.2σ (432 and 175 ppm): an eclipsing binary at 168.8945 d?; odd/even transits offset by 62.6 min (3.1σ): an eccentric eclipsing binary at 168.8945 d?; secondary eclipse at phase 0.377, 65% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 42.23244 d | 122.6 | 9.63 | 10.45 | 30 | residue (inconsistent depths: χ²/dof 9.1; secondary eclipse at phase 0.508, 103% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 90.80511 d | 239.5 | 5.74 | 10.02 | 14 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 14.2) |
| 63.68606 d | 148.2 | 10.2 | 9.699 | 17 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 16.5; odd/even depths differ by 5.2σ; odd/even depths differ by 4.9σ (84 and 233 ppm): an eclipsing binary at 127.3721 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-339 b, Kepler-339 c, Kepler-339 d subtracted; 745,415 points over 5594.69 d, white noise 245.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.82494 d | 230.4 | 7.88 | 12.39 | 16 | threshold (inconsistent depths: χ²/dof 8.8) |
| 84.44888 d | 262.9 | 6.19 | 11.23 | 15 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 16.5; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (438 and 180 ppm): an eclipsing binary at 168.8978 d?; secondary eclipse at phase 0.376, 61% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 90.80453 d | 212.6 | 7.49 | 10.86 | 15 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 16.4) |
| 42.23282 d | 124.1 | 9.03 | 10.42 | 33 | residue (inconsistent depths: χ²/dof 9.0; secondary eclipse at phase 0.509, 96% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 63.68526 d | 150.1 | 10.2 | 10.01 | 19 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 14.9; odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (86 and 234 ppm): an eclipsing binary at 127.3705 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

