# Kepler-1509

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164558338 | 3 | 2 min | 46,797 | 2460480 to 2460559 |
| Kepler | kplr009995771 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1509 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 9.11) | — | 0.01501 +0.00080 −0.00078 | 88.34 +0.29 −0.29 | 0.674 +0.060 −0.076 | 23.26 +1.75 −1.72 | 6.333 +0.254 −0.186 | 225 +25 −23 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455815.44646 ± 0.00734, P 25.4338495 ± 0.000522 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1509 b folded, Kepler](figures/Kepler-1509_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1509 b subtracted; 46,528 points over 79.3176 d, white noise 27040 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6697096 d | 9617 | 0.148 | 6.636 | 98 | candidate |
| 6.256508 d | 8192 | 1.55 | 5.85 | 10 | candidate |
| 15.50781 d | 16500 | 0.784 | 5.221 | 4 | alias |
| 0.5765461 d | 4386 | 0.381 | 5.141 | 110 | candidate |
| 1.300744 d | 5200 | 0.582 | 5.126 | 51 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1509 b subtracted; 54,775 points over 1238.54 d, white noise 428.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.0618 d | 117.8 | 6.43 | 7.673 | 76 | threshold |
| 7.530842 d | 72.59 | 6.37 | 6.618 | 152 | alias (odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (120 and 30 ppm): an eclipsing binary at 15.0617 d?) |
| 30.12336 d | 144.5 | 6.09 | 6.316 | 37 | alias |
| 12.33906 d | 191.5 | 1.18 | 5.73 | 35 | candidate |
| 1.338428 d | 99.26 | 0.422 | 5.574 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

