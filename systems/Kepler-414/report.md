# Kepler-414

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28357724 | 11 | 30 min, 2 min, 3 min | 157,898 | 2458683 to 2460584 |
| Kepler | kplr010878263 | 25 | 29 min, 59 s | 773,112 | 2454954 to 2456424 |

## Kepler-414 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | folded (SNR 8.59) | — | 0.34039 +0.23637 −0.20859 | 81.00 +2.07 −2.07 | 2.039 +0.433 −0.480 | 12.74 +0.58 −0.54 | 0.000 +0.000 −0.000 | 115867 +216786 −98495 | ok, 59 windows |
| Kepler | 175 | folded (SNR 28.7) | — | 0.01495 +0.00053 −0.00047 | 88.92 +0.73 −0.72 | 0.244 +0.147 −0.163 | 12.76 +0.43 −0.53 | 2.758 +0.096 −0.097 | 224 +16 −14 | ok, 85 windows |

TESS: too shallow to time transit by transit; all 67 transits folded at one period: T0 2459635.02527 ± 0.00907, P 4.7000338 ± 0.0000777 d, 2740 ppm in the fold.

Kepler: too shallow to time transit by transit; all 191 transits folded at one period: T0 2455687.36369 ± 0.00251, P 4.6996550 ± 0.0000278 d, 236 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: 85 of 170 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-414 b folded, TESS](figures/Kepler-414_b_tess_fold.svg)

![Kepler-414 b folded, Kepler](figures/Kepler-414_b_kepler_fold.svg)

## Kepler-414 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 7.99) | — | 0.10552 +0.06438 −0.06526 | 84.28 +1.83 −1.81 | 1.671 +0.535 −0.539 | 16.85 +0.72 −0.71 | 0.000 +0.000 −0.000 | 11134 +17732 −9513 | ok, 39 windows |
| Kepler | 117 | 111 | 5.31 | 0.02708 +0.00048 −0.00044 | 88.56 +0.40 −0.35 | 0.431 +0.081 −0.105 | 17.15 +0.76 −0.79 | 2.982 +0.024 −0.024 | 733 +26 −24 | ok, 56 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459634.87702 ± 0.00521, P 7.1700007 ± 0.0000681 d, 3420 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: 56 of 111 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 111 times over 4.0 yr; T0 2455755.420134 ± 0.000461, P 7.17071816 ± 9.0e-6 d; χ²ᵣ 2.657, scatter 11.87 min (median error 5.31 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2741 ± 1490 ms/yr (ΔBIC -4.256).

![O − C of Kepler-414 c](figures/Kepler-414_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-414 c folded, TESS](figures/Kepler-414_c_tess_fold.svg)

![Kepler-414 c folded, Kepler](figures/Kepler-414_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-414 b, Kepler-414 c subtracted; 157,221 points over 1900.97 d, white noise 6669 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Listed: 0.55931 d (21610 ppm, SNR 25.84, 502 transits); 0.7457431 d (22140 ppm, SNR 22.52, 377 transits); 0.9321818 d (22210 ppm, SNR 20.12, 300 transits); 1.118622 d (21340 ppm, SNR 18.06, 246 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.55931 d | 21610 | 1.83 | 25.84 | 502 | threshold (secondary eclipse at phase 0.340, 99% of the transit's depth (SNR 25.5): a companion that bright is a star (eclipsing binary)) |
| 0.7457431 d | 22140 | 1.77 | 22.52 | 377 | threshold (secondary eclipse at phase 0.247, 98% of the transit's depth (SNR 21.9): a companion that bright is a star (eclipsing binary)) |
| 0.9321818 d | 22210 | 1.74 | 20.12 | 300 | threshold (secondary eclipse at phase 0.402, 99% of the transit's depth (SNR 19.7): a companion that bright is a star (eclipsing binary)) |
| 1.118622 d | 21340 | 1.85 | 18.06 | 246 | threshold (secondary eclipse at phase 0.837, 100% of the transit's depth (SNR 18.2): a companion that bright is a star (eclipsing binary)) |
| 1.305058 d | 21840 | 1.79 | 17.02 | 217 | threshold (secondary eclipse at phase 0.143, 100% of the transit's depth (SNR 16.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-414 b, Kepler-414 c subtracted; 770,613 points over 1470.43 d, white noise 702.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5593298 d | 97.41 | 1.76 | 23.73 | 1455 | threshold (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.677, 94% of the transit's depth (SNR 22.4): a companion that bright is a star (eclipsing binary)) |
| 0.7457666 d | 102.1 | 1.78 | 21.67 | 1091 | threshold (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.249, 91% of the transit's depth (SNR 19.7): a companion that bright is a star (eclipsing binary)) |
| 0.9322133 d | 108.8 | 1.62 | 19.82 | 870 | threshold (inconsistent depths: χ²/dof 1.2; secondary eclipse at phase 0.205, 89% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |
| 1.118659 d | 104.7 | 1.72 | 17.83 | 721 | alias (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.160, 95% of the transit's depth (SNR 16.9): a companion that bright is a star (eclipsing binary)) |
| 1.305087 d | 96.99 | 1.83 | 15.81 | 631 | threshold (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.146, 97% of the transit's depth (SNR 15.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

