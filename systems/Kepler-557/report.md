# Kepler-557

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138222081 | 3 | 2 min | 53,741 | 2460340 to 2460559 |
| Kepler | kplr006291033 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-557 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 367 | folded (SNR 76.9) | — | 0.02038 +0.00044 −0.00050 | 82.79 +1.77 −1.46 | 0.582 +0.072 −0.109 | 4.64 +0.36 −0.30 | 5.179 +0.065 −0.054 | 415 +18 −20 | ok, 366 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 390 transits folded at one period: T0 2455695.96348 ± 0.00443, P 3.7059910 ± 0.000039 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-557 b folded, Kepler](figures/Kepler-557_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-557 b subtracted; 53,478 points over 219.427 d, white noise 18800 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.414585 d | 6815 | 0.442 | 6.394 | 30 | candidate |
| 1.442574 d | 6442 | 0.261 | 6.103 | 52 | candidate |
| 0.7175744 d | 1862 | 1.57 | 5.989 | 105 | candidate |
| 2.762297 d | 4112 | 1.04 | 5.516 | 26 | alias |
| 7.300672 d | 10940 | 0.422 | 5.478 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-557 b subtracted; 64,574 points over 1459.45 d, white noise 264.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.509562 d | 101.4 | 1.76 | 9.121 | 194 | threshold (inconsistent depths: χ²/dof 1.5) |
| 13.01925 d | 110.7 | 1.59 | 6.752 | 100 | alias |
| 19.52879 d | 102.1 | 2.46 | 6.401 | 69 | alias |
| 3.254784 d | 54.5 | 1.19 | 5.77 | 167 | alias (odd/even depths differ by 3.8σ; odd/even depths differ by 6.4σ (121 and 0 ppm): an eclipsing binary at 6.5096 d?) |
| 0.6845201 d | 80.08 | 0.121 | 5.702 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

