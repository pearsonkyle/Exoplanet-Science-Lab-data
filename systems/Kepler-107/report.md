# Kepler-107

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27988327 | 10 | 30 min, 2 min, 3 min | 139,659 | 2458683 to 2460584 |
| Kepler | kplr010875245 | 34 | 29 min, 59 s | 1,265,119 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 0.4891 d in 1 of 7 sectors (not reliable); 5-95 % range 4.363 ppt. ZTF g: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-107 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 1.07) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | folded (SNR 37.4) | — | 0.01034 +0.00032 −0.00031 | 88.98 +0.71 −1.05 | 0.120 +0.117 −0.083 | 6.68 +0.11 −0.14 | 3.647 +0.052 −0.046 | 107 +7 −6 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455688.36405 ± 0.00323, P 3.1800218 ± 0.0000242 d, 96.9 ppm in the fold.

Kepler fit: 48 of 286 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.593 +0.034 −0.048 g/cm³, every a/R★ from it): Rp/R★ 0.01009 +0.00168 −0.00169, i 83.35 +1.97 −0.83°, b 0.787 +0.095 −0.234, a/R★ 6.82 +0.13 −0.19.

**Transits and velocities in one fit** (121 velocities: HARPN HARPN · DRS 3.3.12, 121; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.947 m/s, mass < 0.03489 M Jup (95%), e 0.418 +0.228 −0.226 (consistent with zero: under 0.78 at 95%). The catalogue: K 1.44 m/s, 0.01195614 M Jup, e 0.1. Also fitted as velocity signals: Kepler-107 c (K 3.2 m/s), Kepler-107 e (K 2.9 m/s), Kepler-107 d (K 0.8 m/s).

![Kepler-107 b folded, Kepler](figures/Kepler-107_b_kepler_fold.svg)

## Kepler-107 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.94) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 36.1) | — | 0.01047 +0.00030 −0.00032 | 89.25 +0.51 −0.76 | 0.117 +0.113 −0.080 | 8.86 +0.18 −0.20 | 4.231 +0.091 −0.087 | 110 +6 −7 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455687.21649 ± 0.00379, P 4.9014380 ± 0.0000438 d, 107 ppm in the fold.

Kepler fit: 47 of 185 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.593 +0.034 −0.048 g/cm³, every a/R★ from it): Rp/R★ 0.00958 +0.00089 −0.00086, i 88.08 +1.32 −1.32°, b 0.302 +0.208 −0.209, a/R★ 9.10 +0.17 −0.26.

**Transits and velocities in one fit** (116 velocities: HARPN HARPN · DRS 3.3.12, 116; left out as too coarse for this planet: Gaia RVS): K 4.29 +1.10 −1.14 m/s, mass 0.0411 +0.0109 −0.0110 M Jup (13.1 M⊕), e 0.084 +0.108 −0.059 (consistent with zero: under 0.284 at 95%). The catalogue: K 3.29 m/s, 0.03146352 M Jup, e 0.08. Also fitted as velocity signals: Kepler-107 e (K 3.3 m/s), Kepler-107 d (K 1.4 m/s), Kepler-107 b (K 0.9 m/s).

![Kepler-107 c folded, Kepler](figures/Kepler-107_c_kepler_fold.svg)

## Kepler-107 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 10.9) | — | 0.00692 +0.00044 −0.00044 | 88.83 +0.78 −1.03 | 0.256 +0.218 −0.170 | 12.55 +0.40 −0.39 | 4.680 +0.211 −0.342 | 48 +6 −6 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455687.04782 ± 0.00437, P 7.9584103 ± 0.0000824 d, 37.3 ppm in the fold.

Kepler fit: 39 of 117 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.593 +0.034 −0.048 g/cm³, every a/R★ from it): Rp/R★ 0.00676 +0.00140 −0.00153, i 87.83 +1.52 −1.58°, b 0.476 +0.340 −0.334, a/R★ 12.57 +0.23 −0.35.

**Transits and velocities in one fit** (122 velocities: HARPN HARPN · DRS 3.3.12, 122; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.404 m/s, mass < 0.03975 M Jup (95%), e 0.583 +0.224 −0.317 (consistent with zero: under 0.879 at 95%). The catalogue: K 2.1 m/s, 0.02422691 M Jup, e 0.11. Also fitted as velocity signals: Kepler-107 c (K 3.5 m/s), Kepler-107 e (K 3.3 m/s), Kepler-107 b (K 1.0 m/s).

![Kepler-107 d folded, Kepler](figures/Kepler-107_d_kepler_fold.svg)

## Kepler-107 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 62 | 6.12 | 0.01921 +0.00014 −0.00015 | 89.51 +0.33 −0.38 | 0.161 +0.118 −0.105 | 18.73 +0.22 −0.49 | 6.055 +0.025 −0.025 | 369 +6 −6 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 59 windows (the model integrates over the longer exposure).

**All missions on one line:** 62 times over 4.0 yr; T0 2455650.238311 ± 0.000699, P 14.74915900 ± 2.6e-5 d; χ²ᵣ 1.902, scatter 10.78 min (median error 6.12 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6943 ± 4410 ms/yr (ΔBIC -0.5936).

![O − C of Kepler-107 e](figures/Kepler-107_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.593 +0.034 −0.048 g/cm³, every a/R★ from it): Rp/R★ 0.01865 +0.00033 −0.00032, i 89.39 +0.39 −0.36°, b 0.202 +0.112 −0.128, a/R★ 18.97 +0.35 −0.53.

**Transits and velocities in one fit** (122 velocities: HARPN HARPN · DRS 3.3.12, 122; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.552 m/s, mass < 0.07595 M Jup (95%), e 0.062 +0.122 −0.044 (consistent with zero: under 0.289 at 95%). The catalogue: K 3.22 m/s, 0.04436356 M Jup, e 0.1. Also fitted as velocity signals: Kepler-107 c (K 3.6 m/s), Kepler-107 d (K 0.8 m/s), Kepler-107 b (K 0.8 m/s).

![Kepler-107 e folded, Kepler](figures/Kepler-107_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-107 b, Kepler-107 c, Kepler-107 d, Kepler-107 e subtracted; 139,038 points over 1900.97 d, white noise 3715 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.956293 d | 733.2 | 5.24 | 8.98 | 134 | threshold (secondary eclipse at phase 0.502, 95% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 2.934414 d | 774.9 | 5.24 | 7.819 | 89 | threshold |
| 0.9769338 d | 567.2 | 4.01 | 7.816 | 263 | variability (secondary eclipse at phase 0.541, 92% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 1.465393 d | 548.6 | 4.78 | 7.069 | 172 | alias |
| 3.426441 d | 770.9 | 4.2 | 5.946 | 78 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-107 b, Kepler-107 c, Kepler-107 d, Kepler-107 e subtracted; 1,261,492 points over 1470.43 d, white noise 443.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.95371 d | 246.1 | 0.693 | 8.771 | 13 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 31.9) |
| 92.32756 d | 169.2 | 1.49 | 8.009 | 10 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 15, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.0σ (276 and 102 ppm): an eclipsing binary at 184.6551 d?) |
| 80.98896 d | 165.5 | 0.837 | 6.583 | 12 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 18, 16.5σ; another planet's transit or a gap's edge?)) |
| 90.0981 d | 129.5 | 1.4 | 6.542 | 12 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (80 and 205 ppm): an eclipsing binary at 180.1962 d?) |
| 53.86144 d | 62.06 | 2.84 | 5.286 | 16 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-107 b, Kepler-107 c, Kepler-107 d, Kepler-107 e subtracted; 1,400,530 points over 5630.8 d, white noise 455.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.56312 d | 49.52 | 6.12 | 6.233 | 23 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 20, 7.9σ; another planet's transit or a gap's edge?)) |
| 65.38096 d | 33.19 | 7.14 | 4.487 | 20 | candidate (single event: one transit carries 52% of the SNR²) |
| 0.9772183 d | 15.55 | 0.525 | 4.275 | 1088 | alias |
| 2.445796 d | 22 | 0.63 | 4.196 | 441 | alias |
| 4.889122 d | 17.88 | 1.63 | 3.786 | 242 |  (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 300, 15.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

