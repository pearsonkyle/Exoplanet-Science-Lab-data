# Kepler-1870

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138433618 | 9 | 30 min, 2 min, 10 min | 119,099 | 2458683 to 2460559 |
| Kepler | kplr005369827 | 15 | 29 min | 52,282 | 2454954 to 2456424 |

## Kepler-1870 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 298 | folded (SNR 45.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 326 transits folded at one period: T0 2455689.16376 ± 0.000821, P 3.6069426 ± 0.00000698 d, 360 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1870 b subtracted; 118,602 points over 1875.84 d, white noise 6219 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 72.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.36048 d | 265100 | 4.05 | 191.7 | 1 | threshold (1 transit with data; odd/even depths differ by 142.5σ (2959 and 265505 ppm): an eclipsing binary at 190.7210 d?) |
| 75.49153 d | 269400 | 3.81 | 191.2 | 1 | threshold (1 transit with data) |
| 83.26234 d | 256400 | 0.632 | 129.6 | 1 | threshold (1 transit with data) |
| 69.68991 d | 94270 | 3.49 | 109.7 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 121.2σ; another planet's transit or a gap's edge?)) |
| 85.38724 d | 174400 | 0.686 | 109.2 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1870 b subtracted; 52,040 points over 1470.42 d, white noise 134.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.56331 d | 311.1 | 6.95 | 14.03 | 13 | threshold (inconsistent depths: χ²/dof 16.2; odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (484 and 197 ppm): an eclipsing binary at 173.1266 d?; secondary eclipse at phase 0.496, 92% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 0.6815716 d | 25.67 | 5.56 | 12.19 | 1591 | threshold (inconsistent depths: χ²/dof 3.9) |
| 0.7661497 d | 24.22 | 7.43 | 11.78 | 1419 | threshold (inconsistent depths: χ²/dof 3.6) |
| 0.8403863 d | 25.02 | 7.65 | 11.71 | 1292 | threshold (inconsistent depths: χ²/dof 3.8; odd/even transits offset by 117.9 min (6.6σ): an eccentric eclipsing binary at 1.6808 d?) |
| 0.9728212 d | 25.54 | 8.33 | 11.51 | 1121 | threshold (inconsistent depths: χ²/dof 3.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)
