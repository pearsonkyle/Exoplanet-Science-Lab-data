# Kepler-1404

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27766705 | 4 | 2 min | 67,596 | 2460368 to 2460584 |
| Kepler | kplr012021625 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1404 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 12.5) | — | 0.02249 +0.00121 −0.00116 | 88.65 +0.21 −0.19 | 0.741 +0.056 −0.071 | 31.56 +2.57 −2.08 | 2.724 +0.131 −0.158 | 506 +56 −51 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455691.73264 ± 0.00195, P 15.9313707 ± 0.0000738 d, 453 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1404 b folded, Kepler](figures/Kepler-1404_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1404 b subtracted; 67,271 points over 216.64 d, white noise 38710 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.775832 d | 8863 | 2.19 | 12.29 | 123 | threshold (secondary eclipse at phase 0.529, 86% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 0.5818854 d | 7421 | 2.17 | 11.72 | 164 | threshold (odd/even transits offset by -32.6 min (6.1σ): an eccentric eclipsing binary at 1.1638 d?; secondary eclipse at phase 0.336, 97% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |
| 1.16377 d | 8838 | 2.5 | 11.18 | 83 | threshold (secondary eclipse at phase 0.672, 79% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 0.969726 d | 7909 | 2.36 | 10.23 | 95 | threshold (secondary eclipse at phase 0.389, 81% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 1.551682 d | 9642 | 2.2 | 9.552 | 62 | alias (secondary eclipse at phase 0.246, 85% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1404 b subtracted; 64,585 points over 1459.45 d, white noise 627.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.213866 d | 240 | 0.473 | 6.023 | 0 |  (0 transits with data) |
| 4.990229 d | 251.7 | 0.461 | 5.726 | 0 |  (0 transits with data) |
| 0.596648 d | 117.3 | 0.257 | 5.576 | 0 |  (0 transits with data) |
| 7.034083 d | 200.7 | 0.97 | 5.554 | 0 |  (0 transits with data) |
| 0.8922908 d | 111.5 | 0.379 | 5.319 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

