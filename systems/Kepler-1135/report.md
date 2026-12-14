# Kepler-1135

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158114283 | 4 | 2 min | 70,065 | 2460313 to 2460559 |
| Kepler | kplr008611781 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1135 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.74) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 11.3) | — | 0.01273 +0.00058 −0.00061 | 89.84 +0.11 −0.14 | 0.191 +0.167 −0.136 | 70.00 +5.27 −4.17 | 8.236 +0.528 −0.559 | 162 +15 −15 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455717.96004 ± 0.00727, P 76.9593497 ± 0.00133 d, 169 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1135 b folded, Kepler](figures/Kepler-1135_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1135 b subtracted; 69,718 points over 246.344 d, white noise 12150 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.45172 d | 6390 | 3.02 | 6.87 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 58.07451 d | 9448 | 2.14 | 6.857 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 66.08705 d | 9345 | 1.8 | 6.784 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 58.7932 d | 10410 | 1.52 | 6.703 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 28.31897 d | 5502 | 2.77 | 6.569 | 4 | alias (single event: one transit carries 69% of the SNR²; odd/even depths differ by 3.8σ (4655 and 14587 ppm): an eclipsing binary at 56.6379 d?; odd/even transits offset by 80.2 min (5.2σ): an eccentric eclipsing binary at 56.6379 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1135 b subtracted; 64,561 points over 1459.45 d, white noise 218 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.39351 d | 135.6 | 0.91 | 6.213 | 0 |  (0 transits with data) |
| 35.51501 d | 126.5 | 1.84 | 5.872 | 35 | candidate |
| 16.94169 d | 109.9 | 1.02 | 5.695 | 7 | candidate |
| 13.06626 d | 70.93 | 1.75 | 5.485 | 102 | candidate |
| 18.2527 d | 85.5 | 1.73 | 5.456 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

