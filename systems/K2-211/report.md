# K2-211

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399731211 | 6 | 30 min, 2 min | 88,747 | 2458386 to 2460988 |
| K2 | ktwo220256496 | 1 | 29 min | 3,128 | 2457393 to 2457471 |

## K2-211 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 213 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| K2 | 96 | folded (SNR 7.45) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 116 transits folded at one period: T0 2457431.98215 ± 0.0013, P 0.6692218 ± 0.0000386 d, 213 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-211 b subtracted; 88,388 points over 2602.27 d, white noise 4141 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.85533 d | 2701 | 5.27 | 9.84 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 52.7538 d | 2699 | 5.27 | 9.834 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 41.03074 d | 2698 | 5.27 | 9.83 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 67.14121 d | 2697 | 5.27 | 9.827 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 92.31916 d | 2693 | 5.27 | 9.815 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-211 b subtracted; 2,978 points over 78.0084 d, white noise 206.5 ppm; periods 0.5 to 39.004 d; the periodogram's noise floor is SNR 7.87. Listed: 22.12236 d (4341 ppm, SNR 29.78, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.03178 d | 7627 | 1.28 | 30.48 | 1 | alias (1 transit with data) |
| 22.12236 d | 4341 | 1.82 | 29.78 | 3 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, -17.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.8σ; odd/even depths differ by 14.7σ (7170 and 2728 ppm): an eclipsing binary at 44.2447 d?; odd/even transits offset by -23.5 min (14.5σ): an eccentric eclipsing binary at 44.2447 d?) |
| 27.59931 d | 6881 | 1.8 | 29.45 | 1 | alias (1 transit with data) |
| 21.27783 d | 6934 | 1.79 | 29.43 | 1 | alias (1 transit with data) |
| 14.7098 d | 7368 | 0.819 | 27.33 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
