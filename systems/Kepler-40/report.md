# Kepler-40

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272840455 | 8 | 2 min | 142,350 | 2459420 to 2460559 |
| Kepler | kplr010418224 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-40 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | folded (SNR 9.95) | — | 0.05851 +0.00292 −0.00287 | 88.36 +1.12 −1.36 | 0.233 +0.183 −0.159 | 8.03 +0.39 −0.34 | 6.671 +0.332 −0.345 | 3423 +350 −328 | ok, 30 windows |
| Kepler | 156 | 156 | 2.37 | 0.05665 +0.00052 −0.00022 | 88.70 +0.86 −1.19 | 0.181 +0.153 −0.119 | 7.98 +0.11 −0.31 | 6.874 +0.027 −0.018 | 3209 +59 −25 | ok, 156 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459988.55616 ± 0.00646, P 6.8734327 ± 0.000135 d, 3340 ppm in the fold.

**All missions on one line:** 156 times over 4.0 yr; T0 2455644.723332 ± 0.000132, P 6.87316573 ± 2.1e-6 d; χ²ᵣ 0.908, scatter 2.425 min (median error 2.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): -246.9 ± 364 ms/yr (ΔBIC 4.589).

![O − C of Kepler-40 b](figures/Kepler-40_b_oc.svg)

**Transits and velocities in one fit** (11 velocities: SOPHIE · Santerne 2011, 11): K 175.50 +33.50 −28.60 m/s, mass 2.1330 +0.4060 −0.3570 M Jup (677.9 M⊕), e 0.045 +0.052 −0.032 (consistent with zero: under 0.147 at 95%). The catalogue: K 179 m/s, 2.2 M Jup, e 0.

![Kepler-40 b folded, TESS](figures/Kepler-40_b_tess_fold.svg)

![Kepler-40 b folded, Kepler](figures/Kepler-40_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-40 b subtracted; 141,730 points over 1139.21 d, white noise 18820 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.29905 d | 3079 | 1.38 | 6.303 | 48 | unstable |
| 8.614161 d | 2517 | 3.48 | 5.242 | 24 | unstable |
| 9.260949 d | 2871 | 2.5 | 4.998 | 21 | unstable |
| 10.11058 d | 3827 | 1.27 | 4.969 | 21 | alias (single event: one transit carries 60% of the SNR²) |
| 0.7828731 d | 713 | 3.86 | 4.962 | 255 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-40 b subtracted; 51,572 points over 1459.45 d, white noise 258.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.86401 d | 122.7 | 5.72 | 5.358 | 15 | candidate |
| 32.82259 d | 83.32 | 4.94 | 5.044 | 33 | candidate |
| 21.40059 d | 122.8 | 1.17 | 4.467 | 20 | candidate |
| 40.37675 d | 99.49 | 3.58 | 4.371 | 24 | candidate |
| 46.23946 d | 64.51 | 8.12 | 4.166 | 23 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

