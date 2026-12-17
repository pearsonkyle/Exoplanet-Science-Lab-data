# Kepler-908

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139106731 | 7 | 30 min, 2 min | 110,433 | 2458683 to 2460559 |
| Kepler | kplr004278221 | 15 | 29 min, 59 s | 124,434 | 2454954 to 2456424 |

## Kepler-908 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 132 | not recovered (fold SNR 1.42) | — | — | — | — | — | — | — | not run |
| Kepler | 713 | folded (SNR 23.1) | — | 0.00963 +0.00102 −0.00116 | 78.70 +2.18 −1.30 | 0.764 +0.068 −0.139 | 3.86 +0.14 −0.13 | 1.794 +0.332 −0.220 | 93 +21 −21 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 755 transits folded at one period: T0 2455689.16815 ± 0.00112, P 1.3406027 ± 0.00000353 d, 93.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-908 b folded, Kepler](figures/Kepler-908_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-908 b subtracted; 110,007 points over 1875.84 d, white noise 2094 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9942368 d | 1034 | 5.01 | 20.67 | 183 | candidate (secondary eclipse at phase 0.525, 49% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 1.988475 d | 1098 | 4.88 | 15.12 | 91 | alias (secondary eclipse at phase 0.494, 89% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 0.4998256 d | 497.1 | 5.22 | 14.41 | 362 | alias (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 7.0σ; odd/even depths differ by 6.7σ (271 and 734 ppm): an eclipsing binary at 0.9997 d?) |
| 83.44281 d | 7187 | 1.74 | 8.233 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 10.9σ; another planet's transit or a gap's edge?)) |
| 87.4167 d | 7068 | 1.91 | 8.121 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 11.5σ (2971 and 31732 ppm): an eclipsing binary at 174.8334 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-908 b subtracted; 123,813 points over 1470.43 d, white noise 61.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.620127 d | 36.77 | 14.8 | 10.02 | 597 | threshold (inconsistent depths: χ²/dof 1.7) |
| 1.143258 d | 33.85 | 11.2 | 9.602 | 849 | threshold (inconsistent depths: χ²/dof 2.1) |
| 2.28651 d | 40.31 | 11.9 | 8.34 | 423 | alias (inconsistent depths: χ²/dof 2.1) |
| 0.9937376 d | 29.06 | 9.85 | 8.269 | 969 | threshold (inconsistent depths: χ²/dof 2.0) |
| 2.059354 d | 29.68 | 17.4 | 7.789 | 475 | threshold (inconsistent depths: χ²/dof 2.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

