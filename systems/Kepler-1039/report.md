# Kepler-1039

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274020852 | 9 | 30 min, 10 min, 2 min | 84,955 | 2458683 to 2460559 |
| Kepler | kplr009044228 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1039 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 246 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 1431 | folded (SNR 51.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1531 transits folded at one period: T0 2455694.72552 ± 0.00113, P 0.9348872 ± 0.00000252 d, 228 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1039 b subtracted; 84,560 points over 1875.84 d, white noise 6891 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.6367 d | 433600 | 0.263 | 68.17 | 0 | threshold (0 transits with data) |
| 84.30778 d | 427200 | 0.314 | 68.16 | 0 | alias (0 transits with data) |
| 68.83992 d | 417000 | 0.263 | 67.01 | 0 | threshold (0 transits with data) |
| 97.19638 d | 209800 | 0.314 | 49.06 | 0 | threshold (0 transits with data) |
| 14.04373 d | 26160 | 0.365 | 22.46 | 8 | threshold (one transit deviates (epoch 79, 38.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.7σ; odd/even transits offset by -13.5 min (13.2σ): an eccentric eclipsing binary at 28.0875 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1039 b subtracted; 64,610 points over 1459.45 d, white noise 213.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.06036 d | 146.6 | 3.41 | 7.033 | 21 | candidate (one transit deviates (epoch 16, 4.5σ; another planet's transit or a gap's edge?)) |
| 96.00284 d | 256.8 | 1.81 | 6.483 | 12 | candidate |
| 2.732858 d | 37.65 | 1.33 | 5.113 | 336 | alias |
| 1.663188 d | 36.17 | 0.794 | 4.91 | 0 |  (0 transits with data) |
| 1.918126 d | 23.12 | 2.22 | 4.797 | 692 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

