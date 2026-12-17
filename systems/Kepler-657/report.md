# Kepler-657

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159643991 | 2 | 2 min | 31,114 | 2460480 to 2460559 |
| Kepler | kplr010272442 | 17 | 29 min, 59 s | 98,742 | 2454965 to 2456424 |

## Kepler-657 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | 45 | 17.3 | 0.03151 +0.00045 −0.00048 | 89.70 +0.20 −0.33 | 0.137 +0.144 −0.093 | 26.34 +0.56 −0.78 | 7.234 +0.115 −0.095 | 993 +29 −30 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 45 times over 3.9 yr; T0 2455659.050998 ± 0.002290, P 24.54376099 ± 1.4e-4 d; χ²ᵣ 1.82, scatter 23.06 min (median error 17.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -44600 ± 22600 ms/yr (ΔBIC -3.254).

![O − C of Kepler-657 b](figures/Kepler-657_b_oc.svg)

**Velocities:** no velocities.

![Kepler-657 b folded, Kepler](figures/Kepler-657_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-657 b subtracted; 30,939 points over 79.3182 d, white noise 38400 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.05055 d | 45710 | 0.576 | 6.781 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 11.06254 d | 41820 | 0.397 | 6.604 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 19.53545 d | 44590 | 0.542 | 6.483 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 16.12551 d | 45140 | 0.531 | 6.384 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 12.78739 d | 27510 | 0.852 | 6.381 | 3 | candidate (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-657 b subtracted; 98,370 points over 1459.46 d, white noise 424 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 70.27738 d (556.8 ppm, SNR 11.04, 18 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.27738 d | 556.8 | 2.43 | 11.04 | 18 | threshold |
| 35.13973 d | 282.9 | 2.17 | 7.464 | 36 | alias (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 7.9σ; odd/even depths differ by 7.6σ (5 and 582 ppm): an eclipsing binary at 70.2795 d?) |
| 23.42483 d | 163.1 | 3.09 | 6.401 | 55 | alias (inconsistent depths: χ²/dof 2.1) |
| 2.213482 d | 165.2 | 0.27 | 6.213 | 12 | alias |
| 27.70658 d | 274.1 | 1.38 | 6.126 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

