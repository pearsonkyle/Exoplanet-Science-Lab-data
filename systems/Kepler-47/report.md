# Kepler-47

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010020423 | 23 | 29 min, 59 s | 453,203 | 2454965 to 2456424 |

## Kepler-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 26 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-47 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | folded (SNR 18.2) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 4 windows |

Kepler: too shallow to time transit by transit; all 4 transits folded at one period: T0 2455550.46594 ± 0.00417, P 302.7687663 ± 0.003 d, 3060 ppm in the fold.

Kepler fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-47 c folded, Kepler](figures/Kepler-47_c_kepler_fold.svg)

## Kepler-47 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | not recovered (fold SNR 7.88) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.88; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-47 b, Kepler-47 c, Kepler-47 d subtracted; 450,922 points over 1459.46 d, white noise 511.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 50. Listed: 7.448394 d (148200 ppm, SNR 3674, 40 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.448394 d | 148200 | 2.36 | 3674 | 40 | threshold (inconsistent depths: χ²/dof 299.6; odd/even depths differ by 14.1σ; secondary eclipse at phase 0.486, 5457 ppm (SNR 219.7): the planet's dayside, or an eclipsing binary) |
| 14.89683 d | 152000 | 2.31 | 2620 | 20 | alias (inconsistent depths: χ²/dof 89.7; odd/even depths differ by 28.6σ (150416 and 153739 ppm): an eclipsing binary at 29.7937 d?; secondary eclipse at phase 0.500, 97% of the transit's depth (SNR 2555.1): a companion that bright is a star (eclipsing binary)) |
| 22.34528 d | 152400 | 2.27 | 2206 | 14 | alias (inconsistent depths: χ²/dof 84.0; odd/even depths differ by 20.5σ (154747 and 151880 ppm): an eclipsing binary at 44.6906 d?; secondary eclipse at phase 0.333, 100% of the transit's depth (SNR 2190.8): a companion that bright is a star (eclipsing binary)) |
| 3.724316 d | 34310 | 3.43 | 1904 | 210 | alias (inconsistent depths: χ²/dof 47608.5; odd/even depths differ by 3148.3σ; odd/even depths differ by 2552.7σ (103255 and 4671 ppm): an eclipsing binary at 7.4486 d?) |
| 29.79359 d | 138300 | 2.49 | 1832 | 10 | alias (inconsistent depths: χ²/dof 95.9; odd/even depths differ by 7.8σ; odd/even depths differ by 22.8σ (141650 and 138201 ppm): an eclipsing binary at 59.5872 d?; secondary eclipse at phase 0.751, 81% of the transit's depth (SNR 1612.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

