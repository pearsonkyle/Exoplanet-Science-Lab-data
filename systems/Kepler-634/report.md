# Kepler-634

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137089993 | 9 | 30 min, 10 min, 2 min | 88,752 | 2458683 to 2460559 |
| Kepler | kplr005531694 | 17 | 29 min, 59 s | 86,928 | 2454954 to 2456424 |

## Kepler-634 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 239 | folded (SNR 52.5) | — | 0.01264 +0.00021 −0.00018 | 88.85 +0.76 −0.97 | 0.167 +0.133 −0.110 | 8.38 +0.14 −0.26 | 4.709 +0.049 −0.055 | 160 +5 −4 | ok, 248 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 265 transits folded at one period: T0 2455690.85709 ± 0.00391, P 5.1694925 ± 0.0000476 d, 171 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-634 b folded, Kepler](figures/Kepler-634_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-634 b subtracted; 88,275 points over 1875.84 d, white noise 4817 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Listed: 82.04987 d (7411 ppm, SNR 15.12, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.04987 d | 7411 | 9.06 | 15.12 | 3 | candidate (one transit deviates (epoch 13, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (3925 and 9499 ppm): an eclipsing binary at 164.0997 d?) |
| 73.26085 d | 6806 | 8.35 | 14.04 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (3789 and 8803 ppm): an eclipsing binary at 146.5217 d?) |
| 74.12697 d | 6936 | 7.59 | 14.02 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (3871 and 8784 ppm): an eclipsing binary at 148.2539 d?) |
| 75.54629 d | 7121 | 6.5 | 13.56 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |
| 88.79724 d | 5509 | 5.99 | 13.4 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-634 b subtracted; 86,643 points over 1470.42 d, white noise 134.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.113722 d | 41.55 | 2.64 | 7.833 | 153 | threshold |
| 16.2273 d | 50.75 | 2.82 | 7.121 | 79 | alias |
| 18.54582 d | 57.81 | 1.97 | 6.2 | 67 | alias |
| 24.34083 d | 54.86 | 2.98 | 6.177 | 49 | alias |
| 4.056854 d | 19.87 | 2.58 | 5.319 | 313 | alias (odd/even depths differ by 5.8σ; odd/even depths differ by 5.0σ (42 and 5 ppm): an eclipsing binary at 8.1137 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

