# TOI-214

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 167415965 | 40 | 2 min | 673,604 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 6.943 d in 4 of 40 sectors; 5-95 % range 0.5397 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **6.943 d** (TESS).

## TOI-214 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 102 | folded (SNR 17.6) | — | 0.00994 +0.00029 −0.00030 | 89.47 +0.35 −0.41 | 0.221 +0.150 −0.145 | 23.64 +0.62 −1.02 | 3.080 +0.055 −0.057 | 99 +6 −6 | ok, 102 windows |

TESS: too shallow to time transit by transit; all 123 transits folded at one period: T0 2459689.91132 ± 0.00277, P 9.6958890 ± 0.0000342 d, 90.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.762 +0.267 −0.347 g/cm³, every a/R★ from it): Rp/R★ 0.00860 +0.00062 −0.00065, i 89.32 +0.43 −0.41°, b 0.281 +0.161 −0.179, a/R★ 23.94 +0.75 −1.05.

**Transits and velocities in one fit** (88 velocities: HARPS pre-2015, 12; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 27; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 49; left out as too coarse for this planet: CORAVEL · Baranne 1979, Gaia RVS): the amplitude is not measured: K < 1.108 m/s, mass < 0.01073 M Jup (95%), e 0.220 +0.220 −0.154 (consistent with zero: under 0.632 at 95%). The catalogue: K 0.49 m/s, 0.00424758 M Jup, e 0.035. Also fitted as velocity signals: TOI-214 c (K 2.3 m/s).

![TOI-214 b folded, TESS](figures/TOI-214_b_tess_fold.svg)

## TOI-214 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | 50 | 5.17 | 0.02034 +0.00026 −0.00024 | 89.49 +0.29 −0.27 | 0.325 +0.139 −0.179 | 36.46 +1.68 −2.32 | 3.760 +0.023 −0.023 | 414 +11 −10 | ok, 50 windows |

**All missions on one line:** 50 times over 7.4 yr; T0 2459746.761777 ± 0.000788, P 18.55369010 ± 1.5e-5 d; χ²ᵣ 2.777, scatter 9.489 min (median error 5.17 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1080.1 d, half-amplitude 10.22 ± 1.38 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000329.

![O − C of TOI-214 c](figures/TOI-214_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.762 +0.267 −0.347 g/cm³, every a/R★ from it): Rp/R★ 0.02038 +0.00031 −0.00033, i 89.57 +0.26 −0.21°, b 0.277 +0.121 −0.166, a/R★ 36.90 +1.16 −1.61.

**Transits and velocities in one fit** (88 velocities: HARPS pre-2015, 12; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 28; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 48; left out as too coarse for this planet: CORAVEL · Baranne 1979, Gaia RVS): K 2.13 +0.28 −0.29 m/s, mass 0.0256 +0.0038 −0.0038 M Jup (8.1 M⊕), e 0.138 +0.078 −0.076 (consistent with zero: under 0.257 at 95%). The catalogue: K 2.3 m/s, 0.02479325 M Jup, e 0.095. Also fitted as velocity signals: TOI-214 b (K 0.6 m/s).

![TOI-214 c folded, TESS](figures/TOI-214_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-214 b, TOI-214 c subtracted; 670,476 points over 2720.54 d, white noise 395.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.01773 d | 107.8 | 3.43 | 7.314 | 12 | threshold (inconsistent depths: χ²/dof 7.8; odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (56 and 164 ppm): an eclipsing binary at 194.0355 d?) |
| 82.54568 d | 81.06 | 3.63 | 6.246 | 13 | candidate (inconsistent depths: χ²/dof 5.6) |
| 88.13494 d | 117.6 | 2.14 | 6.092 | 11 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 30, 4.4σ; another planet's transit or a gap's edge?)) |
| 41.27161 d | 46.31 | 4.76 | 5.689 | 25 | alias (inconsistent depths: χ²/dof 5.8) |
| 63.56522 d | 128.4 | 1.38 | 5.643 | 12 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 5.6) |

![Periodogram, TESS](figures/residual_tess.svg)

