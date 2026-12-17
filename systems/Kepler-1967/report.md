# Kepler-1967

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268604336 | 9 | 30 min, 10 min, 2 min | 88,052 | 2458683 to 2460559 |
| Kepler | kplr007778621 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1967 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 12.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455691.18717 ± 0.00135, P 7.2816748 ± 0.0000233 d, 97.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1967 b subtracted; 87,670 points over 1875.84 d, white noise 4426 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.07415 d | 52750 | 0.497 | 19.68 | 1 |  (1 transit with data) |
| 93.93804 d | 53210 | 0.497 | 19.48 | 0 |  (0 transits with data) |
| 95.67871 d | 52450 | 0.497 | 19.16 | 1 |  (1 transit with data) |
| 70.14652 d | 36630 | 0.497 | 16.67 | 1 |  (1 transit with data) |
| 83.22159 d | 30140 | 0.497 | 15.46 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1967 b subtracted; 64,570 points over 1459.45 d, white noise 146.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.3813 d | 103.2 | 6.39 | 7.107 | 13 | candidate (inconsistent depths: χ²/dof 6.8; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (60 and 157 ppm): an eclipsing binary at 184.7626 d?) |
| 30.90285 d | 56.06 | 6.08 | 6.507 | 40 | candidate (one transit deviates (epoch 47, 4.7σ; another planet's transit or a gap's edge?)) |
| 4.721276 d | 33.74 | 2 | 6.005 | 285 | candidate |
| 6.320317 d | 33.49 | 2 | 5.116 | 211 | candidate |
| 1.912867 d | 18.83 | 1.62 | 4.767 | 675 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

