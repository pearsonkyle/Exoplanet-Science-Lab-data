# Kepler-948

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138099276 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr006209677 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-948 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.98) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 19.2) | — | 0.01288 +0.00039 −0.00037 | 89.59 +0.28 −0.47 | 0.118 +0.134 −0.082 | 16.53 +0.46 −0.48 | 3.597 +0.092 −0.121 | 166 +10 −9 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 187 transits folded at one period: T0 2455693.53184 ± 0.00297, P 7.7684508 ± 0.0000547 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-948 b folded, Kepler](figures/Kepler-948_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-948 b subtracted; 36,400 points over 52.6537 d, white noise 26380 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.878184 d | 9560 | 1 | 5.078 | 8 | alias |
| 3.068732 d | 9186 | 0.535 | 5.048 | 16 | candidate |
| 3.9882 d | 12400 | 0.381 | 4.955 | 12 | candidate |
| 2.937606 d | 7655 | 0.675 | 4.873 | 17 | alias |
| 1.046478 d | 4878 | 0.587 | 4.815 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-948 b subtracted; 64,592 points over 1459.45 d, white noise 277.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.537418 d | 87.91 | 1.45 | 11.05 | 486 | threshold |
| 5.07485 d | 93.34 | 1.49 | 8.427 | 256 | alias (secondary eclipse at phase 0.499, 89% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 7.612283 d | 106 | 1.45 | 7.65 | 161 | residue |
| 10.14969 d | 100.6 | 1.85 | 7.286 | 135 | alias |
| 1.268723 d | 37.31 | 1.26 | 6.165 | 568 | alias (odd/even depths differ by 5.0σ; odd/even depths differ by 8.5σ (-13 and 91 ppm): an eclipsing binary at 2.5374 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

