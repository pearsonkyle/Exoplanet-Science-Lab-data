# TOI-1814

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 160440924 | 24 | 30 min, 2 min | 254,715 | 2458683 to 2460663 |

## TOI-1814 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | folded (SNR 19.4) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 112 transits folded at one period: T0 2459672.58164 ± 0.00557, P 6.3685971 ± 0.0000621 d, 299 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1814 b subtracted; 253,583 points over 1979.42 d, white noise 1506 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.7894 d | 69680 | 0.414 | 192 | 1 | residue (1 transit with data) |
| 86.98011 d | 48390 | 0.404 | 160.1 | 2 | residue (odd/even depths differ by 110.8σ (72226 and 1066 ppm): an eclipsing binary at 173.9602 d?) |
| 62.56295 d | 49720 | 0.362 | 156.3 | 2 | residue |
| 67.07544 d | 36360 | 0.371 | 134.8 | 3 | residue (odd/even depths differ by 150.3σ (77819 and 602 ppm): an eclipsing binary at 134.1509 d?) |
| 83.24183 d | 34380 | 0.398 | 133.9 | 3 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

