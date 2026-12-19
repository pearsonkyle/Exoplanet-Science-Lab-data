# Kepler-113

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298834019 | 12 | 30 min, 2 min, 3 min | 157,406 | 2458711 to 2460559 |
| Kepler | kplr012252424 | 41 | 29 min, 59 s | 1,534,597 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 5.602 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | folded (SNR 7.75) | — | 0.02888 +0.00244 −0.00248 | 87.88 +0.90 −0.54 | 0.532 +0.121 −0.226 | 14.37 +0.63 −0.59 | 2.224 +0.217 −0.185 | 834 +147 −137 | ok, 58 windows |
| Kepler | 243 | 239 | 5.01 | 0.02489 +0.00039 −0.00040 | 88.96 +0.57 −0.54 | 0.265 +0.119 −0.143 | 14.57 +0.42 −0.62 | 2.469 +0.018 −0.015 | 620 +19 −20 | ok, 60 windows |

TESS: too shallow to time transit by transit; all 71 transits folded at one period: T0 2459634.72839 ± 0.00283, P 4.7539719 ± 0.0000252 d, 872 ppm in the fold.

Kepler fit: 60 of 239 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 239 times over 4.0 yr; T0 2455688.909450 ± 0.000201, P 4.75400382 ± 2.5e-6 d; χ²ᵣ 0.9792, scatter 5.513 min (median error 5.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): 142.2 ± 408 ms/yr (ΔBIC 5.355).

![O − C of Kepler-113 b](figures/Kepler-113_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.511 +0.213 −0.263 g/cm³, every a/R★ from it): Rp/R★ 0.02443 +0.00055 −0.00059, i 89.03 +0.60 −0.58°, b 0.246 +0.129 −0.151, a/R★ 14.42 +0.40 −0.52.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 3356 m/s, mass < 23.5 M Jup (95%), e held. The catalogue: K 5.4 m/s, 0.037 M Jup, e 0.

![Kepler-113 b folded, TESS](figures/Kepler-113_b_tess_fold.svg)

![Kepler-113 b folded, Kepler](figures/Kepler-113_b_kepler_fold.svg)

## Kepler-113 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 5.43) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | 130 | 3.68 | 0.02938 +0.00038 −0.00046 | 88.50 +0.17 −0.19 | 0.582 +0.045 −0.047 | 22.25 +0.84 −0.94 | 2.601 +0.020 −0.017 | 863 +23 −27 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.43; 7.1 and above the same search at other phases are needed).

Kepler fit: 65 of 130 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 130 times over 4.0 yr; T0 2455659.944843 ± 0.000221, P 8.92508316 ± 5.3e-6 d; χ²ᵣ 1.117, scatter 4.635 min (median error 3.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): 854.9 ± 835 ms/yr (ΔBIC 3.697).

![O − C of Kepler-113 c](figures/Kepler-113_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.511 +0.213 −0.263 g/cm³, every a/R★ from it): Rp/R★ 0.03039 +0.00059 −0.00064, i 88.48 +0.13 −0.18°, b 0.585 +0.044 −0.040, a/R★ 21.95 +0.61 −0.79.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 2967 m/s, mass < 25.86 M Jup (95%), e held. The catalogue: K 0.3798 m/s, 0.02737312 M Jup, e 0.

![Kepler-113 c folded, Kepler](figures/Kepler-113_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-113 b, Kepler-113 c subtracted; 156,559 points over 1847.82 d, white noise 5360 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.88318 d | 10750 | 0.775 | 7.941 | 1 |  (1 transit with data) |
| 66.01577 d | 3473 | 2.56 | 7.554 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ (2534 and 6334 ppm): an eclipsing binary at 132.0315 d?) |
| 74.78341 d | 8037 | 1.21 | 7.378 | 1 |  (1 transit with data) |
| 72.39727 d | 4167 | 1.99 | 7.072 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |
| 81.54899 d | 7848 | 0.763 | 7.07 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-113 b, Kepler-113 c subtracted; 1,530,543 points over 1470.43 d, white noise 835.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Listed: 67.75356 d (277.8 ppm, SNR 10.6, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75356 d | 277.8 | 1.41 | 10.6 | 16 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 41.5; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (458 and 105 ppm): an eclipsing binary at 135.5071 d?) |
| 87.41122 d | 251.1 | 2.04 | 10.24 | 12 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (380 and 71 ppm): an eclipsing binary at 174.8224 d?) |
| 53.15855 d | 203 | 1.53 | 9.544 | 22 | threshold (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (303 and 107 ppm): an eclipsing binary at 106.3171 d?) |
| 42.7467 d | 137.3 | 2.85 | 9.229 | 24 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 12, 24.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (79 and 209 ppm): an eclipsing binary at 85.4934 d?) |
| 45.16241 d | 156.7 | 1.93 | 8.931 | 25 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 29.9; odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (243 and 81 ppm): an eclipsing binary at 90.3248 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-113 b, Kepler-113 c subtracted; 1,687,103 points over 5605.67 d, white noise 888.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75514 d | 560.6 | 0.45 | 11.62 | 16 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 7, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 8.3σ (924 and 157 ppm): an eclipsing binary at 135.5103 d?) |
| 87.41142 d | 252.6 | 2.22 | 10.81 | 15 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, 24.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (387 and 69 ppm): an eclipsing binary at 174.8228 d?) |
| 77.63473 d | 266.9 | 1.89 | 10.65 | 15 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 6, 23.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.3σ (60 and 354 ppm): an eclipsing binary at 155.2695 d?) |
| 97.71614 d | 294.9 | 1.8 | 10.59 | 14 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 5, 23.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (457 and 76 ppm): an eclipsing binary at 195.4323 d?) |
| 53.15844 d | 188.3 | 1.81 | 9.671 | 26 | candidate (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 27.8; odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (278 and 99 ppm): an eclipsing binary at 106.3169 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

