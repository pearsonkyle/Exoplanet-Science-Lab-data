# Kepler-1560

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63373449 | 10 | 30 min, 10 min, 2 min | 90,411 | 2458683 to 2460559 |
| Kepler | kplr007610663 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1560 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 449 | folded (SNR 10.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 479 transits folded at one period: T0 2455688.59435 ± 0.00167, P 3.0319755 ± 0.0000119 d, 66.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1560 b subtracted; 89,935 points over 1875.84 d, white noise 3968 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.89. Listed: 94.32443 d (10130 ppm, SNR 10.37, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71288 d | 121000 | 0.479 | 27.45 | 0 | threshold (0 transits with data) |
| 61.80859 d | 121000 | 0.479 | 27.45 | 0 | alias (0 transits with data) |
| 97.91611 d | 60280 | 0.28 | 20.58 | 0 | alias (0 transits with data) |
| 82.56158 d | 34720 | 0.341 | 17.24 | 1 | alias (1 transit with data) |
| 85.2408 d | 16660 | 0.567 | 12.35 | 2 | alias (odd/even depths differ by 5.2σ (22287 and 7349 ppm): an eclipsing binary at 170.4816 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1560 b subtracted; 64,983 points over 1470.42 d, white noise 135.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.21298 d | 138.6 | 7.74 | 10.64 | 63 | threshold (inconsistent depths: χ²/dof 4.2) |
| 36.38497 d | 150.3 | 9.28 | 9.524 | 37 | residue (inconsistent depths: χ²/dof 9.6) |
| 30.31851 d | 133.7 | 8.74 | 9.173 | 46 | residue (inconsistent depths: χ²/dof 8.1) |
| 3.539312 d | 47.9 | 7.65 | 9.038 | 388 | threshold (inconsistent depths: χ²/dof 2.7) |
| 0.9224304 d | 23.71 | 8.27 | 8.971 | 1473 | threshold (inconsistent depths: χ²/dof 2.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

