# KELT-8

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 358516596 | 6 | 2 min | 85,337 | 2459010 to 2460533 |

## KELT-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 42 | 2.61 | 0.11111 +0.00117 −0.00114 | 83.80 +0.52 −0.53 | 0.668 +0.033 −0.036 | 6.44 +0.22 −0.22 | 3.314 +0.037 −0.038 | 12346 +260 −253 | ok, 42 windows |

**All missions on one line:** 42 times over 4.2 yr; T0 2459728.538282 ± 0.000522, P 3.24407844 ± 3.1e-6 d; χ²ᵣ 3.432, scatter 4.897 min (median error 2.61 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 6.919 d, half-amplitude 6.095 ± 0.546 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.55e-18.

![O − C of KELT-8 b](figures/KELT-8_b_oc.svg)

![KELT-8 b folded, TESS](figures/KELT-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-8 b subtracted; 84,903 points over 1522.87 d, white noise 1471 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.27. Listed: 0.5912589 d (3411 ppm, SNR 17.05, 201 transits); 0.7879281 d (3604 ppm, SNR 15.67, 154 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5912589 d | 3411 | 1.78 | 17.05 | 201 | threshold (secondary eclipse at phase 0.648, 91% of the transit's depth (SNR 15.7): a companion that bright is a star (eclipsing binary)) |
| 0.7879281 d | 3604 | 1.75 | 15.67 | 154 | threshold (secondary eclipse at phase 0.508, 98% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 0.9849082 d | 3506 | 1.72 | 13.52 | 123 | threshold (secondary eclipse at phase 0.595, 100% of the transit's depth (SNR 13.3): a companion that bright is a star (eclipsing binary)) |
| 1.772835 d | 920.1 | 7.47 | 13.33 | 72 | threshold (secondary eclipse at phase 0.556, 97% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |
| 1.181889 d | 3615 | 1.81 | 12.88 | 103 | threshold (secondary eclipse at phase 0.329, 97% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

