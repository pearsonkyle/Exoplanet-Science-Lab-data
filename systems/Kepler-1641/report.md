# Kepler-1641

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184426431 | 6 | 2 min | 110,754 | 2459770 to 2460559 |
| Kepler | kplr006221385 | 2 | 29 min | 8,635 | 2456107 to 2456304 |

## Kepler-1641 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 7 | 11.3 | 0.02331 +0.00084 −0.00087 | 89.14 +0.36 −0.28 | 0.440 +0.111 −0.171 | 29.22 +1.72 −1.71 | 4.749 +0.175 −0.163 | 543 +40 −40 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.5 yr; T0 2456186.983328 ± 0.003600, P 19.67211422 ± 1.3e-3 d; χ²ᵣ 1.459, scatter 12.22 min (median error 11.3 min). No flag.

![O − C of Kepler-1641 b](figures/Kepler-1641_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1641 b folded, Kepler](figures/Kepler-1641_b_kepler_fold.svg)

## Kepler-1641 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 5 | 10 | 0.02334 +0.00084 −0.00083 | 89.59 +0.27 −0.25 | 0.292 +0.158 −0.191 | 40.44 +1.95 −2.08 | 5.987 +0.233 −0.192 | 545 +40 −38 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.4 yr; T0 2456226.848374 ± 0.005120, P 32.65946937 ± 3.7e-3 d; χ²ᵣ 2.071, scatter 14.22 min (median error 10 min). No flag.

![O − C of Kepler-1641 c](figures/Kepler-1641_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1641 c folded, Kepler](figures/Kepler-1641_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1641 b, Kepler-1641 c subtracted; 110,320 points over 789.307 d, white noise 16750 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 4.73. Listed: 0.6602824 d (3548 ppm, SNR 13.59, 229 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6602824 d | 3548 | 0.997 | 13.59 | 229 | threshold (secondary eclipse at phase 0.493, 84% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |
| 0.9904167 d | 3334 | 1.4 | 12.13 | 157 | threshold (secondary eclipse at phase 0.343, 84% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 0.8253556 d | 3126 | 1.17 | 11.58 | 187 | threshold (secondary eclipse at phase 0.798, 94% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 1.155496 d | 3028 | 1.3 | 10.01 | 136 | threshold (secondary eclipse at phase 0.711, 95% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 1.320561 d | 3330 | 1.24 | 9.924 | 116 | alias (secondary eclipse at phase 0.255, 94% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1641 b, Kepler-1641 c subtracted; 8,606 points over 196.936 d, white noise 212 ppm; periods 0.5 to 98.468 d; the periodogram's noise floor is SNR 3.16. Listed: 7.314251 d (230.7 ppm, SNR 9.187, 24 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.314251 d | 230.7 | 1.87 | 9.187 | 24 | threshold |
| 14.62314 d | 304.9 | 1.27 | 7.192 | 8 | alias |
| 29.25619 d | 354.9 | 1.74 | 6.423 | 5 | alias |
| 3.657113 d | 103.4 | 2.14 | 6.234 | 48 | alias (odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (213 and 4 ppm): an eclipsing binary at 7.3142 d?) |
| 1.828686 d | 78.61 | 1.85 | 6.227 | 96 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

