# OGLE-TR-56

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 1425441246 | 3 | 2 min | 47,997 | 2459362 to 2460829 |

## OGLE-TR-56 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-56 b subtracted; 45,677 points over 1466.85 d, white noise 492600 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.95758 d | 408900 | 4.74 | 10.61 | 2 | untested (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 30, -5.1σ; another planet's transit or a gap's edge?)) |
| 44.02273 d | 408900 | 4.74 | 10.61 | 2 | untested (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 32, -5.1σ; another planet's transit or a gap's edge?)) |
| 41.43316 d | 408900 | 4.74 | 10.61 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 34, -5.1σ; another planet's transit or a gap's edge?)) |
| 39.13132 d | 408900 | 4.74 | 10.61 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 36, -5.1σ; another planet's transit or a gap's edge?)) |
| 40.24936 d | 408700 | 4.74 | 10.61 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 35, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (125248 and 671468 ppm): an eclipsing binary at 80.4987 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

