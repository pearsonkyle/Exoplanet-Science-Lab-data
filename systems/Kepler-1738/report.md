# Kepler-1738

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272080244 | 1 | 2 min | 14,095 | 2460507 to 2460533 |
| Kepler | kplr010351231 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1738 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 141 | folded (SNR 19) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 154 transits folded at one period: T0 2455695.31714 ± 0.00144, P 7.6746548 ± 0.0000263 d, 429 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1738 b subtracted; 13,995 points over 26.5849 d, white noise 32720 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.30336 d | 27240 | 4.19 | 10.29 | 2 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.1σ (22811 and 41647 ppm): an eclipsing binary at 26.6067 d?) |
| 7.042446 d | 24120 | 2.27 | 7.295 | 2 | unstable (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (40654 and 10533 ppm): an eclipsing binary at 14.0849 d?) |
| 6.655471 d | 10610 | 4.83 | 6.522 | 4 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 22.3; odd/even depths differ by 7.8σ; odd/even depths differ by 7.4σ (25312 and 1074 ppm): an eclipsing binary at 13.3109 d?) |
| 5.565322 d | 16880 | 2.1 | 6.506 | 4 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (5978 and 25166 ppm): an eclipsing binary at 11.1306 d?) |
| 4.744731 d | 18160 | 1.17 | 6.311 | 5 | candidate (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1738 b subtracted; 51,556 points over 1459.45 d, white noise 437.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.16092 d | 195.9 | 1.38 | 5.106 | 46 | candidate |
| 19.15729 d | 158.2 | 1.87 | 4.597 | 53 | candidate |
| 30.80626 d | 263.7 | 1.09 | 4.566 | 6 | alias |
| 83.20666 d | 335.3 | 1.79 | 4.341 | 11 | candidate |
| 46.41491 d | 215.7 | 2.12 | 4.171 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

