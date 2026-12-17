# Kepler-756

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122597885 | 2 | 2 min | 36,361 | 2460507 to 2460559 |
| Kepler | kplr005956656 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-756 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 1097 | folded (SNR 19.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1170 transits folded at one period: T0 2455693.78096 ± 0.00167, P 1.2248738 ± 0.00000485 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-756 b subtracted; 36,191 points over 52.6508 d, white noise 45590 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.78085 d | 26690 | 2.67 | 6.064 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 17.07716 d | 19400 | 3.11 | 5.664 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 6.244052 d | 18970 | 1.02 | 5.298 | 8 | candidate |
| 2.377537 d | 12560 | 0.803 | 5.156 | 22 | candidate |
| 0.7093147 d | 13930 | 0.19 | 5.002 | 71 | candidate (one transit deviates (epoch 52, 7.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-756 b subtracted; 64,585 points over 1459.45 d, white noise 426.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Listed: 46.24613 d (300.5 ppm, SNR 10.85, 28 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.24613 d | 300.5 | 5.5 | 10.85 | 28 | threshold |
| 23.12322 d | 170 | 5.6 | 8.985 | 58 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (62 and 295 ppm): an eclipsing binary at 46.2464 d?) |
| 92.49006 d | 353.2 | 5.45 | 8.643 | 13 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.3σ (493 and 219 ppm): an eclipsing binary at 184.9801 d?) |
| 15.41516 d | 112.4 | 4.89 | 6.492 | 78 | alias (inconsistent depths: χ²/dof 2.5) |
| 11.5613 d | 90.92 | 5.03 | 6.49 | 119 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 6.2σ; odd/even depths differ by 5.5σ (25 and 180 ppm): an eclipsing binary at 23.1226 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

