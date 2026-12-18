# NGTS-26

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 392747437 | 1 | 2 min | 15,710 | 2461127 to 2461151 |

## NGTS-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 8.43 | 0.12350 +0.00596 −0.00554 | 86.85 +0.92 −0.77 | 0.515 +0.103 −0.136 | 9.36 +0.52 −0.47 | 3.688 +0.135 −0.129 | 15252 +1507 −1337 | ok, 5 windows |

**All missions on one line:** 5 times over 0.0 yr; T0 2461137.740401 ± 0.003050, P 4.51809022 ± 2.0e-3 d; χ²ᵣ 1.234, scatter 8.939 min (median error 8.43 min). No flag.

![O − C of NGTS-26 b](figures/NGTS-26_b_oc.svg)

**Transits and velocities in one fit** (13 velocities: HARPS15 EGGS · DRS 3.3.6, 13): K 135.10 +39.60 −34.40 m/s, mass 0.7978 +0.1904 −0.1634 M Jup (253.6 M⊕), e 0.659 +0.063 −0.111, ω 191.6 +11.9 −6.1°. The catalogue: K 36.7 m/s, 0.292 M Jup, e 0.

![NGTS-26 b folded, TESS](figures/NGTS-26_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-26 b subtracted; 15,640 points over 23.9052 d, white noise 18150 ppm; periods 0.5 to 11.953 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.791221 d | 9727 | 1.24 | 5.008 | 3 | candidate (single event: one transit carries 70% of the SNR²) |
| 1.876579 d | 7798 | 0.504 | 4.868 | 11 | candidate |
| 3.704745 d | 5257 | 1.87 | 4.715 | 6 | unstable |
| 1.356496 d | 5188 | 0.703 | 4.655 | 16 | alias |
| 1.857974 d | 6106 | 0.663 | 4.608 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

