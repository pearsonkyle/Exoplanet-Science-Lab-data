# Kepler-103

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121865656 | 9 | 30 min, 2 min | 146,844 | 2458683 to 2460533 |
| Kepler | kplr004914423 | 38 | 29 min, 59 s | 1,393,808 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.959 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-103 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | 74 | 3.94 | 0.02217 +0.00020 −0.00020 | 87.78 +0.12 −0.10 | 0.803 +0.013 −0.017 | 18.68 +0.68 −0.51 | 4.647 +0.023 −0.025 | 491 +9 −9 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 60 windows (the model integrates over the longer exposure).

**All missions on one line:** 74 times over 4.0 yr; T0 2455677.653198 ± 0.000318, P 15.96532591 ± 1.4e-5 d; χ²ᵣ 1.127, scatter 4.529 min (median error 3.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2405 ± 2310 ms/yr (ΔBIC 3.079).

![O − C of Kepler-103 b](figures/Kepler-103_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.505 +0.054 −0.044 g/cm³, every a/R★ from it): Rp/R★ 0.02133 +0.00025 −0.00024, i 87.79 +0.15 −0.13°, b 0.731 +0.021 −0.023, a/R★ 18.95 +0.66 −0.56.

**Transits and velocities in one fit** (87 velocities: HIRES · Weiss 2024, 27; HARPN HARPN · DRS 3.3.12, 60; left out as too coarse for this planet: Gaia RVS): K 2.74 +0.85 −0.80 m/s, mass 0.0381 +0.0119 −0.0111 M Jup (12.1 M⊕), e 0.118 +0.123 −0.084 (consistent with zero: under 0.308 at 95%). The catalogue: K 2.75 m/s, 0.03671793 M Jup, e 0.171. Also fitted as velocity signals: Kepler-103 c (K 4.9 m/s).

![Kepler-103 b folded, Kepler](figures/Kepler-103_b_kepler_fold.svg)

## Kepler-103 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 2 | 36.3 | 0.03296 +0.00247 −0.00265 | 89.62 +0.08 −0.05 | 0.639 +0.073 −0.122 | 95.39 +3.51 −3.62 | 11.960 +1.092 −0.837 | 1086 +169 −168 | ok, 2 windows |
| Kepler | 7 | 7 | 2.68 | 0.03335 +0.00024 −0.00025 | 89.70 +0.04 −0.04 | 0.509 +0.042 −0.048 | 94.62 +2.84 −2.92 | 13.356 +0.050 −0.046 | 1112 +16 −16 | ok, 7 windows |

Kepler fit: Short cadence binned to 300 s in 5 windows (the model integrates over the longer exposure).

**All missions on one line:** 9 times over 14.3 yr; T0 2455667.158606 ± 0.004630, P 179.60844155 ± 2.0e-3 d; χ²ᵣ 43.54, scatter 47.05 min (median error 2.78 min). Flags: excess scatter.

Period change (not significant): -78640 ± 77500 ms/yr (ΔBIC -42.64).

![O − C of Kepler-103 c](figures/Kepler-103_c_oc.svg)

**Kepler and TESS in one fit** (Kepler 7 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.03331 +0.00026 −0.00025, i 89.70 +0.04 −0.04°, P 179.60852018 d (+2.4e-4 −2.6e-4), converged. Each mission alone: Kepler 0.033351 ± 0.000243, TESS 0.0329557 ± 0.00256 (0.15σ apart).

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.505 +0.054 −0.044 g/cm³, every a/R★ from it): Rp/R★ 0.03311 +0.00024 −0.00030, i 89.72 +0.05 −0.04°, b 0.462 +0.045 −0.069, a/R★ 95.12 +3.30 −2.83.

**Transits and velocities in one fit** (87 velocities: HIRES · Weiss 2024, 28; HARPN HARPN · DRS 3.3.12, 59; left out as too coarse for this planet: Gaia RVS): K 5.10 +0.93 −0.97 m/s, mass 0.1611 +0.0288 −0.0305 M Jup (51.2 M⊕), e 0.052 +0.049 −0.039 (consistent with zero: under 0.136 at 95%). The catalogue: K 5.9 m/s, 0.18396719 M Jup, e 0.103. Also fitted as velocity signals: Kepler-103 b (K 2.6 m/s).

**Long baseline:** 9 times over 14.26 yr (Kepler 7, TESS 2): dP/dt -78640 ± 77300 ms/yr (ΔBIC 1.162). No flag.

![All published times of Kepler-103 c](figures/Kepler-103_c_baseline.svg)

![Kepler-103 c folded, TESS](figures/Kepler-103_c_tess_fold.svg)

![Kepler-103 c folded, Kepler](figures/Kepler-103_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-103 b, Kepler-103 c subtracted; 146,237 points over 1849.75 d, white noise 3227 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.71618 d | 1132 | 11.3 | 9.765 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 22, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (504 and 1461 ppm): an eclipsing binary at 161.4324 d?) |
| 61.28385 d | 2052 | 5.19 | 9.678 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 29, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (3001 and 1240 ppm): an eclipsing binary at 122.5677 d?) |
| 68.79408 d | 1469 | 9.56 | 9.581 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 26, 3.3σ; another planet's transit or a gap's edge?)) |
| 85.7459 d | 1050 | 8.74 | 9.017 | 4 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 21, 6.7σ; another planet's transit or a gap's edge?)) |
| 62.99889 d | 1531 | 7.41 | 8.943 | 3 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 28, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (611 and 2669 ppm): an eclipsing binary at 125.9978 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-103 b, Kepler-103 c subtracted; 1,390,057 points over 1470.42 d, white noise 359.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 82.87019 d (117.8 ppm, SNR 11.92, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.87019 d | 117.8 | 3.27 | 11.92 | 13 | threshold (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 75.3; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (70 and 173 ppm): an eclipsing binary at 165.7404 d?) |
| 69.06318 d | 102.7 | 2.61 | 10.59 | 17 | threshold (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 72.0; odd/even depths differ by 9.3σ; odd/even depths differ by 9.4σ (209 and 25 ppm): an eclipsing binary at 138.1264 d?) |
| 34.52871 d | 69.58 | 3 | 10.24 | 30 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 37.1) |
| 61.21038 d | 88.19 | 3.22 | 10.05 | 17 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 29.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (141 and 38 ppm): an eclipsing binary at 122.4208 d?) |
| 41.44665 d | 63.35 | 3.35 | 9.361 | 27 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 35.3; odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (101 and 30 ppm): an eclipsing binary at 82.8933 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-103 b, Kepler-103 c subtracted; 1,536,294 points over 5579.6 d, white noise 363.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.26655 d | 159.6 | 1.9 | 12.35 | 15 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 88.1; odd/even depths differ by 9.8σ; odd/even depths differ by 9.9σ (33 and 290 ppm): an eclipsing binary at 198.5331 d?) |
| 82.87031 d | 118.3 | 3.27 | 12.22 | 17 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 59.2; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (71 and 173 ppm): an eclipsing binary at 165.7406 d?) |
| 76.0861 d | 118.2 | 2.69 | 11.14 | 17 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 13, 30.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 10.5σ (273 and 42 ppm): an eclipsing binary at 152.1722 d?) |
| 86.89237 d | 117 | 2.39 | 10.84 | 19 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 66.8; odd/even depths differ by 5.5σ; odd/even depths differ by 4.6σ (72 and 173 ppm): an eclipsing binary at 173.7847 d?) |
| 34.5288 d | 70.89 | 3 | 10.62 | 37 | candidate (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 32.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

