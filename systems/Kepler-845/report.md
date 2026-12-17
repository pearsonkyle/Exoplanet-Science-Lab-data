# Kepler-845

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417676802 | 5 | 2 min | 80,168 | 2460313 to 2460559 |
| Kepler | kplr011401182 | 22 | 29 min, 59 s | 456,848 | 2454965 to 2456424 |

## Kepler-845 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 124 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 1374 | folded (SNR 88.6) | — | 0.02037 +0.00050 −0.00049 | 88.33 +1.17 −1.40 | 0.152 +0.122 −0.106 | 5.20 +0.10 −0.13 | 1.379 +0.022 −0.023 | 415 +21 −20 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1467 transits folded at one period: T0 2455694.34842 ± 0.00119, P 0.9278597 ± 0.00000261 d, 448 ppm in the fold.

Kepler fit: 101 of 301 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-845 b folded, Kepler](figures/Kepler-845_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-845 b subtracted; 79,703 points over 246.343 d, white noise 15190 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.510398 d | 2883 | 1.99 | 17.17 | 224 | threshold (inconsistent depths: χ²/dof 2.2; odd/even transits offset by -14.2 min (3.8σ): an eccentric eclipsing binary at 1.0208 d?; secondary eclipse at phase 0.352, 92% of the transit's depth (SNR 15.6): a companion that bright is a star (eclipsing binary)) |
| 0.6805078 d | 2913 | 2.18 | 15.69 | 164 | threshold (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.244, 85% of the transit's depth (SNR 13.5): a companion that bright is a star (eclipsing binary)) |
| 1.020749 d | 3193 | 2.16 | 14.32 | 114 | alias (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.162, 82% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 0.8506679 d | 2772 | 2.26 | 13.68 | 131 | unstable (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.203, 93% of the transit's depth (SNR 12.8): a companion that bright is a star (eclipsing binary)) |
| 1.190947 d | 3206 | 2.27 | 13.37 | 93 | threshold (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.278, 78% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-845 b subtracted; 455,867 points over 1459.45 d, white noise 263.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.49225 d | 258.2 | 2.5 | 7.439 | 14 | threshold (inconsistent depths: χ²/dof 5.2) |
| 77.4664 d | 314.2 | 1.4 | 7.313 | 13 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, 6.6σ; another planet's transit or a gap's edge?)) |
| 59.80423 d | 231.6 | 1.7 | 6.868 | 21 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 16, 8.5σ; another planet's transit or a gap's edge?)) |
| 14.91608 d | 72.45 | 3.25 | 6.02 | 88 | alias (one transit deviates (epoch 64, 8.1σ; another planet's transit or a gap's edge?)) |
| 0.8151277 d | 47.44 | 0.424 | 5.977 | 345 | alias (one transit deviates (epoch 907, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

