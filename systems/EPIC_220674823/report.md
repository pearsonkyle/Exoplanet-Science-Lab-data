# EPIC 220674823

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266015990 | 2 | 2 min | 27,772 | 2459448 to 2460233 |
| K2 | ktwo220674823 | 1 | 29 min | 3,232 | 2457392 to 2457471 |

## EPIC 220674823 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 6.36) | — | — | — | — | — | — | — | not run |
| K2 | 122 | folded (SNR 19.5) | — | 0.01622 +0.00058 −0.00055 | 86.67 +2.27 −2.70 | 0.164 +0.131 −0.110 | 2.82 +0.08 −0.08 | 1.578 +0.050 −0.052 | 263 +19 −18 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.36; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 137 transits folded at one period: T0 2457431.71913 ± 0.000899, P 0.5712697 ± 0.0000228 d, 293 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (K2; one stellar density, 1.303 +0.123 −0.102 g/cm³, every a/R★ from it): Rp/R★ 0.01618 +0.00054 −0.00050, i 86.89 +2.13 −2.87°, b 0.153 +0.140 −0.104, a/R★ 2.82 +0.09 −0.08.

**Transits and velocities in one fit** (121 velocities: HIRES · Howard 2025, 33; HARPN HARPN · DRS 3.3.12, 36; PFS · Howard 2025, 12; HARPS15 · DRS 3.3.6, 18; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 22; left out as too coarse for this planet: Gaia RVS, SOPHIE HE · SOPHIE DRS 3.1b (HE), HDS · Howard 2025): K 6.77 +0.43 −0.46 m/s, mass 0.0260 +0.0018 −0.0018 M Jup (8.3 M⊕), e 0.040 +0.049 −0.028 (consistent with zero: under 0.126 at 95%). The catalogue: K 6.05 m/s, 0.02372349 M Jup, e 0. Also fitted as velocity signals: EPIC 220674823 c (K 2.8 m/s).

![EPIC 220674823 b folded, K2](figures/EPIC_220674823_b_k2_fold.svg)

## EPIC 220674823 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 4 | 11.4 | 0.02628 +0.00100 −0.00107 | 88.79 +0.31 −0.24 | 0.482 +0.082 −0.118 | 23.62 +0.85 −0.77 | 3.817 +0.164 −0.158 | 691 +54 −55 | ok, 4 windows |

**All missions on one line:** 4 times over 0.1 yr; T0 2457445.748023 ± 0.002600, P 13.34096749 ± 2.3e-3 d; χ²ᵣ 0.2511, scatter 5.337 min (median error 11.4 min). No flag.

![O − C of EPIC 220674823 c](figures/EPIC_220674823_c_oc.svg)

**All 2 planets of the star in one fit** (K2; one stellar density, 1.303 +0.123 −0.102 g/cm³, every a/R★ from it): Rp/R★ 0.02677 +0.00098 −0.00100, i 88.60 +0.22 −0.16°, b 0.565 +0.052 −0.077, a/R★ 23.06 +0.70 −0.62.

**Transits and velocities in one fit** (139 velocities: HIRES · Howard 2025, 39; HARPN HARPN · DRS 3.3.12, 44; PFS · Howard 2025, 13; HARPS15 · DRS 3.3.6, 20; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 23; left out as too coarse for this planet: Gaia RVS, SOPHIE HE · SOPHIE DRS 3.1b (HE), HDS · Howard 2025): K 3.05 +0.63 −0.59 m/s, mass 0.0320 +0.0057 −0.0060 M Jup (10.2 M⊕), e 0.292 +0.094 −0.078, ω 151.5 +20.2 −318.8°. The catalogue: K 2.27 m/s, 0.02485618 M Jup, e 0.18. Also fitted as velocity signals: EPIC 220674823 b (K 6.7 m/s).

![EPIC 220674823 c folded, K2](figures/EPIC_220674823_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 220674823 b, EPIC 220674823 c subtracted; 27,660 points over 785.108 d, white noise 2286 ppm; periods 0.5 to 28.188 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.18621 d | 681.2 | 0.495 | 5.861 | 33 | candidate |
| 1.548477 d | 730.3 | 0.539 | 5.697 | 25 | candidate |
| 7.268516 d | 737.9 | 1.54 | 5.513 | 8 | candidate |
| 0.7147136 d | 541.6 | 0.418 | 5.473 | 54 | candidate |
| 2.931266 d | 518.9 | 1.7 | 5.183 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 220674823 b, EPIC 220674823 c subtracted; 3,103 points over 77.7427 d, white noise 118.5 ppm; periods 0.5 to 37.821 d; the periodogram's noise floor is SNR 4.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.60855 d | 2113 | 1.27 | 18.42 | 1 |  (1 transit with data) |
| 7.842621 d | 2734 | 0.221 | 17.44 | 0 |  (0 transits with data) |
| 28.79113 d | 1679 | 0.642 | 15.49 | 0 |  (0 transits with data) |
| 21.17731 d | 3806 | 1.07 | 15.07 | 0 | residue (0 transits with data) |
| 9.59532 d | 1536 | 0.343 | 14.88 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

