# K2-43

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 443616612 | 5 | 2 min | 78,194 | 2459282 to 2460285 |
| K2 | ktwo201205469 | 1 | 29 min | 3,306 | 2456811 to 2456890 |

## K2-43 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 10.4) | — | 0.05642 +0.00296 −0.00312 | 89.13 +0.61 −0.81 | 0.215 +0.183 −0.150 | 14.09 +0.77 −0.85 | 1.924 +0.107 −0.096 | 3183 +343 −343 | ok, 32 windows |
| K2 | 19 | 18 | 5.53 | 0.07289 +0.00186 −0.00185 | 89.04 +0.61 −0.82 | 0.255 +0.186 −0.159 | 14.57 +0.66 −0.87 | 1.938 +0.058 −0.053 | 5313 +274 −266 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 38 transits folded at one period: T0 2459784.74056 ± 0.00188, P 3.4712480 ± 0.0000226 d, 3360 ppm in the fold.

**All missions on one line:** 18 times over 0.2 yr; T0 2456844.596705 ± 0.000882, P 3.47134077 ± 1.4e-4 d; χ²ᵣ 1.207, scatter 7.864 min (median error 5.53 min). No flag.

No period stands out in the O − C.

![O − C of K2-43 b](figures/K2-43_b_oc.svg)

![K2-43 b folded, TESS](figures/K2-43_b_tess_fold.svg)

![K2-43 b folded, K2](figures/K2-43_b_k2_fold.svg)

## K2-43 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| K2 | 34 | folded (SNR 9.02) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 36 transits folded at one period: T0 2456849.99144 ± 0.00106, P 2.1990134 ± 0.000102 d, 1790 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-43 b, K2-43 c subtracted; 77,911 points over 1003.33 d, white noise 14360 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.53508 d | 6363 | 10.9 | 12.97 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 55.6384 d | 6363 | 10.9 | 12.97 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 45.52016 d | 5114 | 10.1 | 11.7 | 4 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 12.9) |
| 33.38566 d | 5187 | 6.6 | 11.15 | 4 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 11.4) |
| 60.07236 d | 8663 | 3.38 | 10.75 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-43 b, K2-43 c subtracted; 3,192 points over 79.6432 d, white noise 873.1 ppm; periods 0.5 to 39.822 d; the periodogram's noise floor is SNR 5.04. Listed: 33.17741 d (9172 ppm, SNR 17.18, 2 transits); 28.9243 d (6641 ppm, SNR 14.96, 3 transits); 16.58757 d (6176 ppm, SNR 14.21, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.95243 d | 30960 | 0.509 | 20.95 | 0 | threshold (0 transits with data) |
| 24.31573 d | 37890 | 0.792 | 18.36 | 0 | residue (0 transits with data) |
| 31.23524 d | 32110 | 0.732 | 18.31 | 0 | residue (0 transits with data) |
| 21.48381 d | 28860 | 0.627 | 18.3 | 0 | residue (0 transits with data) |
| 23.58724 d | 33400 | 0.85 | 18.3 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
