# Kepler-1199

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270696519 | 8 | 30 min, 10 min, 2 min, 3 min | 59,558 | 2458683 to 2460559 |
| Kepler | kplr010212441 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1199 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 17.3) | — | 0.00855 +0.00029 −0.00027 | 89.22 +0.53 −0.70 | 0.270 +0.205 −0.179 | 19.60 +0.86 −1.59 | 5.673 +0.164 −0.186 | 73 +5 −5 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455688.35557 ± 0.0048, P 15.0444654 ± 0.00017 d, 70.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1199 b folded, Kepler](figures/Kepler-1199_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1199 b subtracted; 59,251 points over 1875.84 d, white noise 3280 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.8. Listed: 1.875565 d (4076 ppm, SNR 38.36, 106 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.875565 d | 4076 | 1.72 | 38.36 | 106 | threshold (inconsistent depths: χ²/dof 10.1) |
| 0.9377844 d | 2497 | 1.55 | 31.93 | 215 | alias (inconsistent depths: χ²/dof 8.0; odd/even depths differ by 22.5σ; odd/even depths differ by 22.7σ (4292 and 743 ppm): an eclipsing binary at 1.8756 d?) |
| 3.751135 d | 4216 | 1.71 | 27.22 | 50 | alias (inconsistent depths: χ²/dof 11.0; secondary eclipse at phase 0.497, 89% of the transit's depth (SNR 25.6): a companion that bright is a star (eclipsing binary)) |
| 5.626686 d | 4737 | 1.52 | 24.37 | 36 | alias (inconsistent depths: χ²/dof 10.7; secondary eclipse at phase 0.665, 85% of the transit's depth (SNR 20.8): a companion that bright is a star (eclipsing binary)) |
| 0.6251883 d | 1433 | 1.63 | 22.92 | 322 | alias (inconsistent depths: χ²/dof 6.9) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1199 b subtracted; 65,042 points over 1470.42 d, white noise 113.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.101128 d | 32.5 | 0.868 | 6.14 | 0 |  (0 transits with data) |
| 12.2427 d | 45.2 | 1.36 | 6.064 | 78 | candidate |
| 1.366817 d | 8.001 | 4.23 | 5.759 | 991 | alias |
| 5.463519 d | 26.29 | 1.5 | 5.642 | 242 | candidate |
| 1.305866 d | 20.83 | 0.555 | 5.583 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
