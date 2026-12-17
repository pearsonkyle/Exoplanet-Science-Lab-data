# Kepler-808

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26417717 | 4 | 2 min | 66,967 | 2460313 to 2460559 |
| Kepler | kplr010975146 | 22 | 29 min, 59 s | 456,848 | 2454965 to 2456424 |

## Kepler-808 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 2009 | folded (SNR 83.3) | — | 0.01761 +0.00057 −0.00059 | 84.09 +2.18 −1.67 | 0.417 +0.095 −0.144 | 4.03 +0.17 −0.17 | 1.127 +0.031 −0.027 | 310 +21 −20 | ok, not converged, 148 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2150 transits folded at one period: T0 2455694.23819 ± 0.000937, P 0.6313310 ± 0.0000014 d, 379 ppm in the fold.

Kepler fit: 148 of 443 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-808 b folded, Kepler](figures/Kepler-808_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-808 b subtracted; 66,595 points over 246.343 d, white noise 10990 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 9.02. Listed: 54.05738 d (21170 ppm, SNR 8.744, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.1072 d | 62520 | 2.08 | 40.24 | 1 | threshold (1 transit with data; odd/even depths differ by 15.1σ (62521 and 14551 ppm): an eclipsing binary at 122.2144 d?; odd/even transits offset by 60.1 min (9.2σ): an eccentric eclipsing binary at 122.2144 d?) |
| 66.02514 d | 62490 | 2.08 | 40.23 | 1 | alias (1 transit with data; odd/even depths differ by 20.0σ (6301 and 62521 ppm): an eclipsing binary at 132.0503 d?) |
| 62.86948 d | 36780 | 2.26 | 33.12 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.0σ; odd/even depths differ by 24.0σ (59848 and 6091 ppm): an eclipsing binary at 125.7390 d?) |
| 65.00382 d | 38420 | 2.08 | 32.71 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.7σ; odd/even depths differ by 23.7σ (62521 and 6372 ppm): an eclipsing binary at 130.0076 d?) |
| 52.08225 d | 38960 | 2.08 | 32.55 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -18.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.6σ; odd/even depths differ by 23.7σ (62521 and 4850 ppm): an eclipsing binary at 104.1645 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-808 b subtracted; 455,844 points over 1459.45 d, white noise 210.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9333838 d | 60.87 | 4.92 | 24 | 1378 | threshold (inconsistent depths: χ²/dof 1.3) |
| 1.866827 d | 60.88 | 5.24 | 17.76 | 690 | residue (one transit deviates (epoch 427, 6.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.526, 87% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 2.800198 d | 66.94 | 4.23 | 13.68 | 456 | alias (secondary eclipse at phase 0.325, 94% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 4.667277 d | 68.52 | 5.51 | 12.99 | 272 | residue (secondary eclipse at phase 0.796, 85% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 3.73351 d | 62.71 | 5.11 | 12.7 | 344 | alias (secondary eclipse at phase 0.257, 97% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

