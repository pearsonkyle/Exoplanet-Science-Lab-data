# Kepler-1665

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122442334 | 9 | 30 min, 10 min, 2 min | 87,390 | 2458683 to 2460559 |
| Kepler | kplr005786676 | 17 | 29 min, 59 s | 86,931 | 2454954 to 2456424 |

## Kepler-1665 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | 94 | 4.82 | 0.03177 +0.00044 −0.00044 | 88.10 +0.11 −0.12 | 0.836 +0.016 −0.018 | 25.21 +1.02 −1.04 | 2.194 +0.036 −0.031 | 1009 +28 −27 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 94 times over 4.0 yr; T0 2455729.006090 ± 0.000363, P 11.95475059 ± 1.1e-5 d; χ²ᵣ 1.412, scatter 5.541 min (median error 4.82 min). Flags: periodic candidate.

Strongest period in the O − C: 408.87 d, half-amplitude 3.606 ± 0.661 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000855.

![O − C of Kepler-1665 b](figures/Kepler-1665_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1665 b folded, Kepler](figures/Kepler-1665_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1665 b subtracted; 86,921 points over 1875.84 d, white noise 4545 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Listed: 0.701439 d (990.2 ppm, SNR 12.55, 323 transits); 0.5611498 d (858.4 ppm, SNR 12.26, 409 transits); 0.8417277 d (1019 ppm, SNR 10.55, 266 transits); 0.982003 d (1018 ppm, SNR 10.38, 236 transits); 1.262591 d (939.9 ppm, SNR 9.351, 182 transits); 1.122313 d (882.5 ppm, SNR 8.78, 203 transits); 1.544356 d (1112 ppm, SNR 8.6, 152 transits); 1.683453 d (1161 ppm, SNR 8.597, 134 transits); 2.384898 d (1173 ppm, SNR 8.106, 93 transits); 1.823739 d (938.2 ppm, SNR 7.652, 129 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.701439 d | 990.2 | 1.78 | 12.55 | 323 | threshold (secondary eclipse at phase 0.406, 83% of the transit's depth (SNR 10.4): a companion that bright is a star (eclipsing binary)) |
| 0.5611498 d | 858.4 | 1.8 | 12.26 | 409 | threshold (secondary eclipse at phase 0.513, 81% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 0.8417277 d | 1019 | 1.48 | 10.55 | 266 | threshold (secondary eclipse at phase 0.159, 87% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 0.982003 d | 1018 | 1.63 | 10.38 | 236 | threshold (secondary eclipse at phase 0.862, 86% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 1.402878 d | 1067 | 1.82 | 9.805 | 165 | alias (secondary eclipse at phase 0.802, 84% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1665 b subtracted; 86,663 points over 1470.42 d, white noise 155.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.02068 d | 47.18 | 3.85 | 6.055 | 75 | alias |
| 22.94779 d | 73.68 | 1.83 | 5.125 | 49 | alias |
| 13.8127 d | 52.6 | 1.95 | 5.091 | 93 | candidate |
| 6.540106 d | 28.56 | 2.8 | 4.904 | 194 | candidate |
| 28.2692 d | 56.2 | 3.3 | 4.892 | 43 | candidate (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

