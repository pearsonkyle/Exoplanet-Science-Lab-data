# HAT-P-37

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267572272 | 12 | 30 min, 2 min | 168,830 | 2458711 to 2460559 |

## HAT-P-37 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | 68 | 6.82 | 0.13472 +0.00202 −0.00217 | 86.41 +0.52 −0.43 | 0.554 +0.045 −0.063 | 9.02 +0.34 −0.28 | 2.314 +0.029 −0.027 | 18151 +548 −581 | ok, not converged, 68 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 68 times over 4.2 yr; T0 2460171.200304 ± 0.001030, P 2.79745708 ± 1.0e-5 d; χ²ᵣ 14.36, scatter 53.75 min (median error 6.82 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -5837 ± 1940 ms/yr (ΔBIC -125.4).

![O − C of HAT-P-37 b](figures/HAT-P-37_b_oc.svg)

![HAT-P-37 b folded, TESS](figures/HAT-P-37_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-37 b subtracted; 167,935 points over 1847.82 d, white noise 5719 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Listed: 0.6532021 d (17120 ppm, SNR 33.91, 395 transits); 0.8709352 d (17990 ppm, SNR 30.76, 297 transits); 1.088672 d (17370 ppm, SNR 26.51, 235 transits); 1.306409 d (18380 ppm, SNR 25.72, 200 transits); 1.52414 d (17680 ppm, SNR 23, 174 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6532021 d | 17120 | 1.83 | 33.91 | 395 | threshold (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.330, 98% of the transit's depth (SNR 33.4): a companion that bright is a star (eclipsing binary)) |
| 0.8709352 d | 17990 | 1.83 | 30.76 | 297 | threshold (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.510, 95% of the transit's depth (SNR 29.2): a companion that bright is a star (eclipsing binary)) |
| 1.088672 d | 17370 | 1.86 | 26.51 | 235 | threshold (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.201, 98% of the transit's depth (SNR 26.2): a companion that bright is a star (eclipsing binary)) |
| 1.306409 d | 18380 | 1.82 | 25.72 | 200 | threshold (inconsistent depths: χ²/dof 2.6; secondary eclipse at phase 0.666, 98% of the transit's depth (SNR 24.9): a companion that bright is a star (eclipsing binary)) |
| 1.52414 d | 17680 | 1.76 | 23 | 174 | threshold (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.280, 98% of the transit's depth (SNR 22.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

