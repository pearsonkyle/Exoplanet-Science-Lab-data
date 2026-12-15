# Kepler-1622

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273047792 | 10 | 30 min, 10 min, 3 min, 2 min | 86,643 | 2458683 to 2460559 |
| Kepler | kplr010615440 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1622 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 1.86) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 10.5) | — | 0.00899 +0.00057 −0.00056 | 87.41 +0.24 −0.25 | 0.813 +0.033 −0.043 | 17.96 +1.01 −1.02 | 2.753 +0.197 −0.184 | 81 +11 −10 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 111 transits folded at one period: T0 2455694.52954 ± 0.00285, P 10.8118863 ± 0.0000731 d, 69.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1622 b folded, Kepler](figures/Kepler-1622_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1622 b subtracted; 86,117 points over 1875.84 d, white noise 7135 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.34796 d | 256400 | 0.74 | 105.6 | 1 | threshold (1 transit with data) |
| 59.5646 d | 188700 | 0.74 | 90.73 | 1 | alias (1 transit with data) |
| 79.4204 d | 180700 | 0.682 | 87 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 9, -45.5σ; another planet's transit or a gap's edge?)) |
| 44.67308 d | 178800 | 0.682 | 86.18 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 24, -46.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 54.6σ; odd/even depths differ by 56.6σ (261586 and 1695 ppm): an eclipsing binary at 89.3462 d?) |
| 75.24901 d | 166100 | 0.682 | 81.06 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -44.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1622 b subtracted; 51,564 points over 1459.45 d, white noise 133.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.32306 d | 73.19 | 4.51 | 5.871 | 17 | candidate |
| 18.71504 d | 35.82 | 4.79 | 5.292 | 56 | alias |
| 43.42576 d | 71.26 | 2.4 | 4.998 | 24 | candidate (one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 35.86877 d | 61.34 | 2.42 | 4.794 | 30 | candidate |
| 8.631194 d | 36.12 | 1.57 | 4.645 | 120 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

