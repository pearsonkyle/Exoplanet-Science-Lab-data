# Kepler-1645

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28229515 | 4 | 2 min | 70,446 | 2460313 to 2460584 |
| Kepler | kplr010989274 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-1645 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 16.8) | — | 0.01459 +0.00048 −0.00043 | 88.17 +0.25 −0.25 | 0.608 +0.048 −0.066 | 18.94 +0.92 −0.91 | 5.322 +0.105 −0.107 | 213 +14 −13 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455693.34311 ± 0.00469, P 16.1780036 ± 0.00018 d, 190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1645 b folded, Kepler](figures/Kepler-1645_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1645 b subtracted; 70,053 points over 271.472 d, white noise 18770 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.53714 d | 10660 | 6.1 | 9.16 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 35.58578 d | 7955 | 6.05 | 8.062 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 7, -3.2σ; another planet's transit or a gap's edge?)) |
| 40.97031 d | 8129 | 5.85 | 6.877 | 3 | candidate (one transit deviates (epoch 6, -2.5σ; another planet's transit or a gap's edge?)) |
| 14.0508 d | 6782 | 3.8 | 6.85 | 6 | candidate |
| 27.79278 d | 4515 | 8.07 | 6.731 | 4 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1776 and 7397 ppm): an eclipsing binary at 55.5856 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1645 b subtracted; 51,290 points over 1459.45 d, white noise 278.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.475087 d | 2531 | 0.605 | 97.4 | 0 | threshold (0 transits with data) |
| 25.42621 d | 2689 | 1.04 | 80.18 | 4 | alias (odd/even depths differ by 13.9σ (3182 and 2250 ppm): an eclipsing binary at 50.8524 d?; odd/even transits offset by 1.4 min (3.4σ): an eccentric eclipsing binary at 50.8524 d?) |
| 69.21647 d | 7601 | 0.418 | 77.42 | 0 | threshold (0 transits with data) |
| 16.95026 d | 2462 | 0.692 | 72.67 | 0 | alias (0 transits with data) |
| 4.237544 d | 1292 | 0.574 | 69.42 | 0 | alias (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

