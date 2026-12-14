# Kepler-1310

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120043638 | 7 | 2 min | 123,801 | 2459391 to 2460533 |
| Kepler | kplr005513012 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1310 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 255 | part by part | — | 0.02961 +0.00013 −0.00028 | 88.64 +0.97 −1.58 | 0.082 +0.097 −0.058 | 3.45 +0.14 −0.14 | 1.558 +0.069 −0.065 | 877 +8 −17 | ok, 255 windows |
| Kepler | 1519 | folded (SNR 37.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459433.30507 ± null, P 0.6771805 ± 0.0000129 d, 655 ppm in the fold.

Kepler: too shallow to time transit by transit; all 1633 transits folded at one period: T0 2455677.80098 ± 0.00107, P 0.6793352 ± 0.00000177 d, 203 ppm in the fold.

TESS fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1310 b folded, TESS](figures/Kepler-1310_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1310 b subtracted; 123,268 points over 1142.48 d, white noise 10010 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Listed: 2.703623 d (9104 ppm, SNR 57.58, 65 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.703623 d | 9104 | 4.94 | 57.58 | 65 | threshold (inconsistent depths: χ²/dof 15.8) |
| 5.407194 d | 8643 | 5.24 | 40.81 | 34 | alias (inconsistent depths: χ²/dof 16.6; secondary eclipse at phase 0.505, 101% of the transit's depth (SNR 38.9): a companion that bright is a star (eclipsing binary)) |
| 1.351794 d | 4166 | 5.47 | 39.39 | 131 | alias (inconsistent depths: χ²/dof 21.7; odd/even depths differ by 41.6σ; odd/even depths differ by 40.8σ (54 and 8637 ppm): an eclipsing binary at 2.7036 d?) |
| 0.9011875 d | 2820 | 5.23 | 31.72 | 196 | alias (inconsistent depths: χ²/dof 17.0) |
| 10.81431 d | 9102 | 5.28 | 30.95 | 18 | alias (inconsistent depths: χ²/dof 17.5; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (9938 and 8155 ppm): an eclipsing binary at 21.6286 d?; secondary eclipse at phase 0.750, 104% of the transit's depth (SNR 30.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1310 b subtracted; 50,029 points over 1426.41 d, white noise 239.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.36726 d | 291.4 | 3.14 | 7.494 | 14 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 6.4) |
| 92.65105 d | 506.5 | 1.87 | 6.476 | 5 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.0σ (851 and 225 ppm): an eclipsing binary at 185.3021 d?) |
| 96.14687 d | 293.4 | 3.24 | 6.415 | 8 | candidate |
| 89.66311 d | 351.4 | 1.84 | 6.215 | 10 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 5, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (514 and 86 ppm): an eclipsing binary at 179.3262 d?) |
| 14.26035 d | 115.7 | 2.36 | 6.128 | 72 | candidate (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

