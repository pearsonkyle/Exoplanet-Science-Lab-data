# LTT 1445 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98796344 | 4 | 2 min | 56,776 | 2458411 to 2461345 |

## LTT 1445 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 1.22 | 0.04958 +0.00076 −0.00078 | 89.10 +0.18 −0.15 | 0.558 +0.061 −0.086 | 30.78 +1.78 −1.59 | 1.390 +0.018 −0.017 | 2459 +76 −76 | ok, 14 windows |

**All missions on one line:** 14 times over 8.0 yr; T0 2459988.186516 ± 0.000221, P 5.35876748 ± 8.9e-7 d; χ²ᵣ 0.8602, scatter 1.094 min (median error 1.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 108.9 ± 125 ms/yr (ΔBIC 1.879).

![O − C of LTT 1445 A b](figures/LTT_1445_A_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 18.210 +1.650 −2.320 g/cm³, every a/R★ from it): Rp/R★ 0.04857 +0.00071 −0.00071, i 89.48 +0.30 −0.26°, b 0.274 +0.124 −0.155, a/R★ 30.24 +0.89 −1.34. LTT 1445 A c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (152 velocities: HARPS pre-2015, 9; HARPS post-2015, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 19; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 84): K 2.13 +0.32 −0.33 m/s, mass 0.0074 +0.0011 −0.0011 M Jup (2.3 M⊕), e 0.054 +0.052 −0.038 (consistent with zero: under 0.149 at 95%). The catalogue: K 2.47 m/s, 0.00858954 M Jup, e 0.18. Also fitted as velocity signals: LTT 1445 A c (K 1.2 m/s).

![LTT 1445 A b folded, TESS](figures/LTT_1445_A_b_tess_fold.svg)

## LTT 1445 A c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 8.36) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 27 windows |

TESS: too shallow to time transit by transit; all 36 transits folded at one period: T0 2459877.68981 ± 0.000582, P 3.1238983 ± 0.00000215 d, 1290 ppm in the fold.

TESS fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 18.210 +1.650 −2.320 g/cm³, every a/R★ from it): Rp/R★ 0.05888 +0.09899 −0.01959, i 87.25 +0.18 −0.30°, b 0.994 +0.117 −0.041, a/R★ 21.10 +0.62 −0.94. LTT 1445 A c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (151 velocities: HARPS pre-2015, 9; HARPS post-2015, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 19; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 83): K 1.37 +0.27 −0.27 m/s, mass 0.0039 +0.0008 −0.0008 M Jup (1.3 M⊕), e 0.091 +0.118 −0.068 (consistent with zero: under 0.377 at 95%). The catalogue: K 1.67 m/s, 0.00484538 M Jup, e 0.223. Also fitted as velocity signals: LTT 1445 A b (K 2.2 m/s).

![LTT 1445 A c folded, TESS](figures/LTT_1445_A_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LTT 1445 A b, LTT 1445 A c subtracted; 56,206 points over 2934.33 d, white noise 1054 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.57. Listed: 1.395892 d (655.5 ppm, SNR 15.3, 63 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.395892 d | 655.5 | 6.55 | 15.3 | 63 | candidate |
| 2.781009 d | 711 | 4.95 | 8.862 | 30 | alias (secondary eclipse at phase 0.482, 96% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 20.93886 d | 1047 | 5.93 | 6.799 | 6 | alias |
| 8.342884 d | 888.6 | 4.76 | 6.271 | 11 | alias |
| 31.69704 d | 2119 | 4.38 | 6.165 | 2 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

