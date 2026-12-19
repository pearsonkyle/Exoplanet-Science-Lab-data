# Kepler-1990

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269119490 | 9 | 30 min, 2 min, 10 min | 99,550 | 2458683 to 2460559 |
| Kepler | kplr008456679 | 40 | 29 min, 59 s | 1,519,020 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 22.61 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1990 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 130 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 726 | 720 | 1.64 | 0.02821 +0.00038 −0.00023 | 87.52 +1.43 −1.65 | 0.253 +0.148 −0.143 | 5.86 +0.16 −0.30 | 2.269 +0.010 −0.009 | 796 +22 −13 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler fit: 80 of 720 windows fitted (one in 9), to keep the fit under 60000 points.

**All missions on one line:** 720 times over 4.0 yr; T0 2455651.703665 ± 0.000042, P 1.73513628 ± 2.1e-7 d; χ²ᵣ 1.13, scatter 2.267 min (median error 1.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): 34.52 ± 37.7 ms/yr (ΔBIC 5.63).

![O − C of Kepler-1990 b](figures/Kepler-1990_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.088 +0.249 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.02839 +0.00068 −0.00052, i 85.80 +2.60 −2.15°, b 0.409 +0.152 −0.244, a/R★ 5.57 +0.40 −0.51.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1605 m/s, mass < 9.703 M Jup (95%), e held.

![Kepler-1990 b folded, Kepler](figures/Kepler-1990_b_kepler_fold.svg)

## Kepler-1990 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 311 | folded (SNR 23.6) | — | 0.00826 +0.00043 −0.00041 | 87.67 +1.46 −1.43 | 0.417 +0.190 −0.252 | 10.22 +0.89 −1.11 | 2.786 +0.089 −0.133 | 68 +7 −7 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 337 transits folded at one period: T0 2455693.52861 ± 0.00252, P 4.0684238 ± 0.0000244 d, 67 ppm in the fold.

Kepler fit: 78 of 311 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.088 +0.249 −0.273 g/cm³, every a/R★ from it): Rp/R★ 0.00898 +0.00118 −0.00115, i 86.18 +1.62 −0.88°, b 0.658 +0.122 −0.284, a/R★ 9.84 +0.70 −0.90.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 1501 m/s, mass < 11.97 M Jup (95%), e held.

![Kepler-1990 c folded, Kepler](figures/Kepler-1990_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1990 b, Kepler-1990 c subtracted; 98,918 points over 1875.84 d, white noise 7783 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.15. Listed: 98.33725 d (24550 ppm, SNR 10.35, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.33725 d | 24550 | 3.67 | 10.35 | 2 | candidate (single event: one transit carries 76% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (17483 and 32520 ppm): an eclipsing binary at 196.6745 d?) |
| 83.20975 d | 23860 | 3.67 | 10.11 | 3 | alias (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (17486 and 32001 ppm): an eclipsing binary at 166.4195 d?) |
| 97.32687 d | 20070 | 4.32 | 9.088 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (10424 and 31975 ppm): an eclipsing binary at 194.6537 d?) |
| 65.98858 d | 22910 | 3.09 | 8.739 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 16, -3.3σ; another planet's transit or a gap's edge?)) |
| 86.45685 d | 17550 | 3.67 | 8.678 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (9734 and 32513 ppm): an eclipsing binary at 172.9137 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1990 b, Kepler-1990 c subtracted; 1,514,349 points over 1459.45 d, white noise 476.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.735144 d | 29.54 | 4.57 | 20.42 | 728 | residue (inconsistent depths: χ²/dof 2.9) |
| 0.8675632 d | 16.04 | 4.53 | 15.6 | 1454 | residue (inconsistent depths: χ²/dof 2.3; odd/even depths differ by 13.2σ; odd/even depths differ by 13.2σ (3 and 30 ppm): an eclipsing binary at 1.7351 d?) |
| 3.470295 d | 30.5 | 4.87 | 15.5 | 363 | residue (inconsistent depths: χ²/dof 3.5; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (38 and 24 ppm): an eclipsing binary at 6.9406 d?; secondary eclipse at phase 0.497, 86% of the transit's depth (SNR 13.3): a companion that bright is a star (eclipsing binary)) |
| 4.068373 d | 30.8 | 5.13 | 15.21 | 312 | residue (inconsistent depths: χ²/dof 2.3) |
| 6.940605 d | 40.86 | 4.34 | 13.52 | 178 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.247, 70% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1990 b, Kepler-1990 c subtracted; 1,613,826 points over 5594.7 d, white noise 481.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.05624 d | 88.73 | 3.32 | 9.446 | 30 | alias (inconsistent depths: χ²/dof 5.0; odd/even transits offset by -62.3 min (3.3σ): an eccentric eclipsing binary at 104.1125 d?) |
| 48.58239 d | 111.8 | 2.07 | 9.088 | 29 | candidate (inconsistent depths: χ²/dof 11.8) |
| 87.31018 d | 96.83 | 4.27 | 8.981 | 18 | candidate (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 15.0) |
| 86.51227 d | 79.03 | 5.68 | 8.385 | 18 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 12.6) |
| 94.72929 d | 80.31 | 5.15 | 8.008 | 16 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (39 and 123 ppm): an eclipsing binary at 189.4586 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

