# Kepler-251

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272489533 | 2 | 2 min | 36,543 | 2460507 to 2460559 |
| Kepler | kplr008247638 | 24 | 29 min, 59 s | 676,735 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 580.4 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 5.788 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-251 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.57) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | folded (SNR 15.3) | — | 0.01504 +0.00075 −0.00074 | 88.45 +1.04 −1.32 | 0.345 +0.220 −0.226 | 12.28 +1.15 −1.28 | 2.792 +0.203 −0.183 | 226 +23 −22 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 214 transits folded at one period: T0 2455692.73818 ± 0.00235, P 4.7909023 ± 0.0000267 d, 189 ppm in the fold.

Kepler fit: 94 of 188 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.646 +0.291 −0.469 g/cm³, every a/R★ from it): Rp/R★ 0.01379 +0.00167 −0.00182, i 88.69 +0.88 −1.27°, b 0.285 +0.257 −0.192, a/R★ 12.59 +0.70 −1.33.

**Velocities:** no velocities.

![Kepler-251 b folded, Kepler](figures/Kepler-251_b_kepler_fold.svg)

## Kepler-251 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 39.6) | — | 0.02762 +0.00084 −0.00061 | 89.33 +0.44 −0.56 | 0.353 +0.217 −0.227 | 30.11 +1.66 −3.68 | 4.057 +0.054 −0.055 | 763 +47 −33 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455686.19531 ± 0.00348, P 16.5141322 ± 0.000136 d, 735 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.646 +0.291 −0.469 g/cm³, every a/R★ from it): Rp/R★ 0.02799 +0.00096 −0.00092, i 89.26 +0.41 −0.51°, b 0.372 +0.189 −0.196, a/R★ 28.74 +1.60 −3.04.

**Velocities:** no velocities.

![Kepler-251 c folded, Kepler](figures/Kepler-251_c_kepler_fold.svg)

## Kepler-251 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | 23 | 12.4 | 0.02968 +0.00084 −0.00065 | 89.58 +0.29 −0.33 | 0.329 +0.203 −0.224 | 45.35 +2.38 −4.51 | 4.953 +0.065 −0.065 | 881 +51 −38 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 23 times over 3.9 yr; T0 2455565.778737 ± 0.001710, P 30.13301117 ± 1.4e-4 d; χ²ᵣ 1.099, scatter 11.41 min (median error 12.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): 11970 ± 20000 ms/yr (ΔBIC 2.743).

![O − C of Kepler-251 d](figures/Kepler-251_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.646 +0.291 −0.469 g/cm³, every a/R★ from it): Rp/R★ 0.02889 +0.00112 −0.00086, i 89.56 +0.29 −0.37°, b 0.330 +0.213 −0.212, a/R★ 42.91 +2.39 −4.53.

**Velocities:** no velocities.

![Kepler-251 d folded, Kepler](figures/Kepler-251_d_kepler_fold.svg)

## Kepler-251 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | folded (SNR 7.19) | — | 0.04703 +0.02286 −0.02732 | 87.93 +1.51 −1.20 | 3.432 +2.224 −2.514 | 95.48 +23.23 −13.47 | 0.000 +3.838 −0.000 | 2212 +2673 −1823 | ok, 1 window |
| Kepler | 8 | 7 | 11 | 0.03326 +0.00211 −0.00245 | 89.50 +0.14 −0.12 | 0.841 +0.054 −0.100 | 97.34 +21.94 −14.04 | 4.692 +0.215 −0.208 | 1106 +145 −157 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 1 transits folded at one period: T0 2460512.22976 ± 0.0101, P 98.9316411 ± 0.229 d, 155000 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 7 times over 3.3 yr; T0 2455629.537343 ± 0.003080, P 99.64102579 ± 1.2e-3 d; χ²ᵣ 0.5292, scatter 8.133 min (median error 11 min). No flag.

![O − C of Kepler-251 e](figures/Kepler-251_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.646 +0.291 −0.469 g/cm³, every a/R★ from it): Rp/R★ 0.03363 +0.00170 −0.00144, i 89.49 +0.04 −0.08°, b 0.852 +0.036 −0.027, a/R★ 95.24 +5.31 −10.06.

**Velocities:** no velocities.

![Kepler-251 e folded, TESS](figures/Kepler-251_e_tess_fold.svg)

![Kepler-251 e folded, Kepler](figures/Kepler-251_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-251 b, Kepler-251 c, Kepler-251 d, Kepler-251 e subtracted; 36,367 points over 52.654 d, white noise 122400 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.72825 d | 389100 | 5.45 | 15.84 | 1 | threshold (1 transit with data) |
| 13.71145 d | 211000 | 3.75 | 11.35 | 3 | threshold (single event: one transit carries 52% of the SNR²) |
| 16.80948 d | 149700 | 5.74 | 10.1 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.2σ; odd/even depths differ by 12.3σ (4348 and 377616 ppm): an eclipsing binary at 33.6190 d?) |
| 4.417257 d | 46850 | 4.34 | 6.946 | 12 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 21.5) |
| 2.208249 d | 31240 | 4.45 | 6.532 | 24 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 11.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (46182 and 15432 ppm): an eclipsing binary at 4.4165 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-251 b, Kepler-251 c, Kepler-251 d, Kepler-251 e subtracted; 674,773 points over 1459.46 d, white noise 1772 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.55035 d | 283.7 | 1.51 | 6.831 | 30 | candidate |
| 97.32676 d | 371.7 | 2.07 | 6.397 | 11 | residue |
| 4.665031 d | 121.9 | 0.935 | 6.007 | 100 | alias (one transit deviates (epoch 161, 3.7σ; another planet's transit or a gap's edge?)) |
| 0.735493 d | 66.44 | 0.453 | 5.593 | 608 | candidate |
| 2.587282 d | 94.52 | 0.739 | 5.546 | 175 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-251 b, Kepler-251 c, Kepler-251 d, Kepler-251 e subtracted; 520,978 points over 5548.76 d, white noise 1774 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.19253 d | 337.1 | 2.36 | 6.352 | 13 | residue (one transit deviates (epoch 2, 4.3σ; another planet's transit or a gap's edge?)) |
| 82.80402 d | 332 | 4.32 | 6.25 | 7 | residue |
| 99.68857 d | 241.1 | 5 | 5.695 | 9 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, 4.9σ; another planet's transit or a gap's edge?)) |
| 61.85099 d | 307.3 | 2.41 | 5.683 | 13 | residue |
| 89.05184 d | 255.5 | 4.81 | 5.557 | 8 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

