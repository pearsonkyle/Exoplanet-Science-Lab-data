# Kepler-1673

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377782148 | 11 | 30 min, 2 min | 152,380 | 2458683 to 2460559 |
| Kepler | kplr011126381 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1673 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 30 | 12.3 | 0.02359 +0.00049 −0.00054 | 89.43 +0.18 −0.16 | 0.426 +0.091 −0.128 | 42.74 +2.02 −2.23 | 5.634 +0.103 −0.100 | 557 +23 −25 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.9 yr; T0 2455662.427951 ± 0.003830, P 33.78870766 ± 3.1e-4 d; χ²ᵣ 7.773, scatter 50.56 min (median error 12.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -58380 ± 52600 ms/yr (ΔBIC -6.183).

![O − C of Kepler-1673 b](figures/Kepler-1673_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1673 b folded, Kepler](figures/Kepler-1673_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1673 b subtracted; 151,702 points over 1875.84 d, white noise 7103 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Listed: 0.8817041 d (2940 ppm, SNR 31.88, 275 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8817041 d | 2940 | 1.35 | 31.88 | 275 | threshold (secondary eclipse at phase 0.498, 33% of the transit's depth (SNR 10.4): a companion that bright is a star (eclipsing binary)) |
| 1.763412 d | 3015 | 1.31 | 22.9 | 139 | alias (secondary eclipse at phase 0.500, 95% of the transit's depth (SNR 21.7): a companion that bright is a star (eclipsing binary)) |
| 2.645143 d | 3322 | 1.18 | 19.73 | 89 | alias (secondary eclipse at phase 0.669, 91% of the transit's depth (SNR 17.9): a companion that bright is a star (eclipsing binary)) |
| 1.322571 d | 2216 | 1.19 | 18.36 | 171 | alias (inconsistent depths: χ²/dof 1.5; odd/even depths differ by 8.9σ; odd/even depths differ by 9.4σ (1030 and 3311 ppm): an eclipsing binary at 2.6451 d?; secondary eclipse at phase 0.331, 93% of the transit's depth (SNR 17.1): a companion that bright is a star (eclipsing binary)) |
| 3.526854 d | 3512 | 1.1 | 17.74 | 65 | alias (secondary eclipse at phase 0.253, 96% of the transit's depth (SNR 16.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1673 b subtracted; 51,307 points over 1459.45 d, white noise 153.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.85529 d | 184.1 | 2.91 | 7.64 | 15 | candidate (inconsistent depths: χ²/dof 3.5) |
| 82.2493 d | 83.9 | 15.7 | 7.173 | 13 | candidate (inconsistent depths: χ²/dof 8.3) |
| 59.64061 d | 101.2 | 6.41 | 7.082 | 19 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 13, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (142 and 51 ppm): an eclipsing binary at 119.2812 d?) |
| 34.07735 d | 67.01 | 8.58 | 6.795 | 30 | residue (inconsistent depths: χ²/dof 5.4) |
| 22.7286 d | 72.56 | 4.81 | 6.66 | 45 | alias (inconsistent depths: χ²/dof 4.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)
