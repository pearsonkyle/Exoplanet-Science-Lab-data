# Kepler-1930

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169560572 | 6 | 30 min, 10 min, 2 min | 63,137 | 2458683 to 2460559 |
| Kepler | kplr004947556 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1930 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 7.92) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455688.61953 ± 0.000942, P 13.0267058 ± 0.0000289 d, 249 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1930 b subtracted; 62,847 points over 1875.84 d, white noise 4996 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.78868 d | 16570 | 2.39 | 17.83 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 20.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.3σ; odd/even depths differ by 21.7σ (9233 and 72644 ppm): an eclipsing binary at 133.5774 d?) |
| 70.6553 d | 14520 | 3.09 | 17.03 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 19.5σ; another planet's transit or a gap's edge?)) |
| 79.87121 d | 14510 | 3.09 | 17.02 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (7628 and 60742 ppm): an eclipsing binary at 159.7424 d?) |
| 87.47799 d | 14510 | 3.09 | 17.02 | 2 | untested (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 20.9σ (7628 and 60746 ppm): an eclipsing binary at 174.9560 d?) |
| 93.04558 d | 17470 | 3.64 | 16.51 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 18.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1930 b subtracted; 64,920 points over 1470.42 d, white noise 149.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.547872 d | 78.05 | 18.7 | 12 | 395 | threshold (inconsistent depths: χ²/dof 2.9) |
| 85.67991 d | 556.2 | 2.96 | 9.742 | 16 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 34.9; odd/even depths differ by 8.6σ; odd/even depths differ by 8.4σ (1056 and 98 ppm): an eclipsing binary at 171.3598 d?) |
| 96.30912 d | 541.1 | 6.03 | 9.733 | 14 | threshold (inconsistent depths: χ²/dof 29.7; odd/even depths differ by 10.4σ; odd/even depths differ by 10.4σ (70 and 1231 ppm): an eclipsing binary at 192.6182 d?) |
| 68.54792 d | 431.6 | 4.34 | 9.618 | 22 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 25.7) |
| 72.35355 d | 431.1 | 5.04 | 9.433 | 20 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 14.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

