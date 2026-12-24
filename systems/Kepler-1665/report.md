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

**TESS:** Kepler-1665 b subtracted; 86,931 points over 1875.84 d, white noise 4547 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Listed: 0.7014416 d (991.5 ppm, SNR 12.45, 324 transits); 0.5611498 d (861.1 ppm, SNR 12.21, 410 transits); 0.982007 d (976.7 ppm, SNR 10.41, 236 transits); 0.8417277 d (1013 ppm, SNR 10.39, 266 transits); 1.262591 d (938.2 ppm, SNR 9.266, 182 transits); 1.544356 d (1113 ppm, SNR 8.526, 152 transits); 1.683453 d (1154 ppm, SNR 8.463, 134 transits); 2.384898 d (1175 ppm, SNR 8.064, 93 transits); 1.964035 d (1006 ppm, SNR 7.717, 115 transits); 1.823739 d (937.1 ppm, SNR 7.587, 129 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7014416 d | 991.5 | 1.78 | 12.45 | 324 | threshold (secondary eclipse at phase 0.406, 85% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 0.5611498 d | 861.1 | 1.8 | 12.21 | 410 | threshold (secondary eclipse at phase 0.513, 81% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 0.982007 d | 976.7 | 1.77 | 10.41 | 236 | threshold (secondary eclipse at phase 0.864, 92% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |
| 0.8417277 d | 1013 | 1.48 | 10.39 | 266 | threshold (secondary eclipse at phase 0.159, 87% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.402875 d | 1074 | 1.82 | 9.785 | 166 | alias (secondary eclipse at phase 0.802, 83% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |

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
