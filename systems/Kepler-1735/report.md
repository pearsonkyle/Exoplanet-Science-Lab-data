# Kepler-1735

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123206821 | 10 | 10 min, 2 min, 3 min | 122,526 | 2459391 to 2460559 |
| Kepler | kplr010118816 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1735 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 181 | folded (SNR 11.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 188 transits folded at one period: T0 2455697.63881 ± 0.00153, P 7.7178850 ± 0.0000296 d, 261 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1735 b subtracted; 121,826 points over 1168.56 d, white noise 15610 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.69618 d | 68280 | 5.69 | 30.47 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 4, -7.5σ; another planet's transit or a gap's edge?)) |
| 85.1379 d | 61270 | 4.46 | 24.27 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, -8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 10.8σ (82404 and 26156 ppm): an eclipsing binary at 170.2758 d?) |
| 98.98334 d | 29410 | 3.46 | 15.67 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 9, 24.9σ; another planet's transit or a gap's edge?)) |
| 13.51618 d | 9559 | 1.81 | 12.13 | 16 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 116.6) |
| 28.68097 d | 11220 | 1.75 | 9.262 | 8 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 33, 35.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.8σ (24109 and 4090 ppm): an eclipsing binary at 57.3619 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1735 b subtracted; 64,567 points over 1459.45 d, white noise 484.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.32283 d | 365.9 | 1.67 | 6.206 | 26 | candidate |
| 2.82886 d | 169.6 | 0.403 | 6.049 | 0 |  (0 transits with data) |
| 33.25035 d | 221.9 | 2.65 | 5.956 | 41 | candidate |
| 4.33523 d | 185.4 | 0.505 | 5.954 | 0 |  (0 transits with data) |
| 11.15734 d | 141.2 | 2.19 | 5.806 | 118 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

