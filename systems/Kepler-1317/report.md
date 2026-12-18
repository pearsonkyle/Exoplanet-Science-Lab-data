# Kepler-1317

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63005467 | 2 | 2 min | 36,238 | 2460507 to 2460559 |
| Kepler | kplr006690836 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1317 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 90 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 2336 | folded (SNR 50.6) | — | 0.01753 +0.00051 −0.00048 | 84.82 +3.04 −2.67 | 0.312 +0.142 −0.179 | 3.46 +0.14 −0.16 | 1.230 +0.035 −0.034 | 307 +18 −16 | ok, 2306 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2503 transits folded at one period: T0 2455694.34631 ± 0.00111, P 0.5688753 ± 0.0000015 d, 297 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1317 b folded, Kepler](figures/Kepler-1317_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1317 b subtracted; 36,077 points over 52.6537 d, white noise 27970 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.7738 d | 23100 | 0.877 | 6.065 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 15.52519 d | 22950 | 0.755 | 5.704 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 2.487043 d | 6737 | 1.12 | 5.223 | 20 | candidate |
| 1.458683 d | 6500 | 0.567 | 4.749 | 35 | candidate |
| 2.237956 d | 8531 | 0.499 | 4.536 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1317 b subtracted; 64,567 points over 1459.45 d, white noise 387.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.080114 d | 34.2 | 4.33 | 7.217 | 1243 | threshold (inconsistent depths: χ²/dof 1.4) |
| 0.5542906 d | 28.73 | 3.1 | 7.039 | 2418 | alias (inconsistent depths: χ²/dof 1.3) |
| 1.66274 d | 39.05 | 3.29 | 5.708 | 814 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.6009111 d | 20.48 | 3.92 | 5.414 | 2228 | alias (inconsistent depths: χ²/dof 1.4) |
| 1.108587 d | 32.37 | 2.88 | 5.403 | 1210 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

