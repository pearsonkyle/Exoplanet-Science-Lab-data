# Kepler-764

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273129679 | 2 | 2 min | 32,128 | 2460507 to 2460559 |
| Kepler | kplr010157458 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-764 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.73) | — | — | — | — | — | — | — | not run |
| Kepler | 141 | folded (SNR 16.6) | — | 0.01618 +0.00048 −0.00045 | 89.57 +0.29 −0.39 | 0.121 +0.108 −0.081 | 16.07 +0.37 −0.37 | 3.506 +0.070 −0.076 | 262 +16 −14 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455697.93115 ± 0.00312, P 7.3368625 ± 0.0000544 d, 245 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-764 b folded, Kepler](figures/Kepler-764_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-764 b subtracted; 31,935 points over 52.6542 d, white noise 34410 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.35669 d | 12480 | 1.92 | 5.427 | 5 | candidate |
| 16.13785 d | 26950 | 0.969 | 5.252 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 2.744409 d | 12160 | 0.581 | 5.186 | 16 | candidate |
| 5.652511 d | 10220 | 1.61 | 5.152 | 8 | candidate |
| 3.987928 d | 11560 | 0.85 | 5.15 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-764 b subtracted; 51,548 points over 1459.45 d, white noise 418.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.577922 d | 95.53 | 2.76 | 7.332 | 234 | threshold |
| 43.10394 d | 275.8 | 1.58 | 5.347 | 26 | candidate |
| 3.596646 d | 207 | 0.248 | 5.101 | 0 |  (0 transits with data) |
| 2.289001 d | 42.14 | 3.17 | 4.909 | 466 | alias (odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (88 and 1 ppm): an eclipsing binary at 4.5780 d?) |
| 0.6445875 d | 60.36 | 0.412 | 4.784 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

