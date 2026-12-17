# Kepler-38

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158316612 | 9 | 2 min | 158,557 | 2458683 to 2460533 |
| Kepler | kplr006762829 | 22 | 29 min, 59 s | 446,261 | 2454965 to 2456424 |

## Kepler-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-38 b subtracted; 157,898 points over 1849.78 d, white noise 10040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.6. Listed: 18.7952 d (21110 ppm, SNR 69.58, 12 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.7952 d | 21110 | 8.63 | 69.58 | 12 | threshold (one transit deviates (epoch 39, -3.1σ; another planet's transit or a gap's edge?)) |
| 37.59109 d | 21810 | 8.55 | 52.68 | 7 | alias (secondary eclipse at phase 0.501, 90% of the transit's depth (SNR 43.4): a companion that bright is a star (eclipsing binary)) |
| 9.397623 d | 10500 | 9.14 | 52.12 | 24 | alias (inconsistent depths: χ²/dof 95.4; odd/even depths differ by 46.4σ; odd/even depths differ by 46.3σ (20500 and 1799 ppm): an eclipsing binary at 18.7952 d?) |
| 75.18242 d | 21720 | 9 | 47.84 | 6 | alias (secondary eclipse at phase 0.250, 92% of the transit's depth (SNR 36.1): a companion that bright is a star (eclipsing binary)) |
| 56.38669 d | 20060 | 9 | 44.04 | 5 | alias (one transit deviates (epoch 20, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (17874 and 21699 ppm): an eclipsing binary at 112.7734 d?; secondary eclipse at phase 0.334, 107% of the transit's depth (SNR 37.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-38 b subtracted; 444,083 points over 1459.46 d, white noise 178.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 35.9. Listed: 18.79276 d (10630 ppm, SNR 1185, 67 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.79276 d | 10630 | 8.63 | 1185 | 67 | threshold (inconsistent depths: χ²/dof 33654.0; odd/even depths differ by 6.1σ; odd/even depths differ by 5.7σ (10567 and 10669 ppm): an eclipsing binary at 37.5855 d?; secondary eclipse at phase 0.494, 652 ppm (SNR 79.8): the planet's dayside, or an eclipsing binary) |
| 9.397985 d | 5017 | 9.14 | 867.9 | 128 | alias (inconsistent depths: χ²/dof 24154.4; odd/even depths differ by 791.7σ; odd/even depths differ by 791.4σ (699 and 9864 ppm): an eclipsing binary at 18.7960 d?) |
| 37.59675 d | 10770 | 8.55 | 854.4 | 34 | alias (inconsistent depths: χ²/dof 33610.6; odd/even depths differ by 85.5σ; odd/even depths differ by 86.1σ (9579 and 11759 ppm): an eclipsing binary at 75.1935 d?; secondary eclipse at phase 0.501, 93% of the transit's depth (SNR 800.5): a companion that bright is a star (eclipsing binary)) |
| 56.39348 d | 11720 | 9.01 | 802 | 23 | alias (inconsistent depths: χ²/dof 37166.1; odd/even depths differ by 23.8σ; odd/even depths differ by 23.7σ (11353 and 12046 ppm): an eclipsing binary at 112.7870 d?; secondary eclipse at phase 0.667, 82% of the transit's depth (SNR 620.7): a companion that bright is a star (eclipsing binary)) |
| 75.17147 d | 12000 | 8.44 | 699 | 18 | alias (inconsistent depths: χ²/dof 37985.3; odd/even depths differ by 44.6σ; odd/even depths differ by 42.6σ (11175 and 12655 ppm): an eclipsing binary at 150.3429 d?; secondary eclipse at phase 0.750, 91% of the transit's depth (SNR 588.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

