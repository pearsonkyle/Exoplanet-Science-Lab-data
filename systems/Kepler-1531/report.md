# Kepler-1531

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120424814 | 9 | 30 min, 10 min, 2 min | 82,792 | 2458683 to 2460533 |
| Kepler | kplr004242692 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1531 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 198 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| Kepler | 1189 | folded (SNR 29.1) | — | 0.00742 +0.00043 −0.00035 | 83.42 +4.84 −5.99 | 0.399 +0.247 −0.287 | 3.43 +0.36 −0.48 | 2.341 +0.165 −0.137 | 55 +7 −5 | ok, 273 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1269 transits folded at one period: T0 2455688.43940 ± 0.0019, P 1.1385465 ± 0.00000509 d, 58.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1531 b folded, Kepler](figures/Kepler-1531_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1531 b subtracted; 82,363 points over 1849.77 d, white noise 3799 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.28. Listed: 88.67779 d (15490 ppm, SNR 17.82, 2 transits); 70.41856 d (7192 ppm, SNR 14.66, 2 transits); 90.32511 d (13020 ppm, SNR 14.07, 2 transits); 86.98539 d (5250 ppm, SNR 13.83, 3 transits); 96.59072 d (13570 ppm, SNR 13.39, 2 transits); 85.27413 d (13940 ppm, SNR 13.37, 2 transits); 98.58598 d (5340 ppm, SNR 12.17, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.67779 d | 15490 | 4.57 | 17.82 | 2 | threshold (single event: one transit carries 91% of the SNR²; odd/even depths differ by 10.5σ (17258 and 4587 ppm): an eclipsing binary at 177.3556 d?) |
| 70.41856 d | 7192 | 4.96 | 14.66 | 2 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.3σ; odd/even depths differ by 11.3σ (3925 and 16523 ppm): an eclipsing binary at 140.8371 d?) |
| 90.32511 d | 13020 | 2.3 | 14.07 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 8.2σ; another planet's transit or a gap's edge?)) |
| 86.98539 d | 5250 | 4.57 | 13.83 | 3 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.8σ; odd/even depths differ by 13.0σ (17261 and 3210 ppm): an eclipsing binary at 173.9708 d?) |
| 96.59072 d | 13570 | 1.97 | 13.39 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 3, 7.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1531 b subtracted; 65,046 points over 1470.42 d, white noise 116 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.46592 d | 80.3 | 3.68 | 6.19 | 16 | candidate |
| 7.48463 d | 37.26 | 1.43 | 5.999 | 161 | candidate (odd/even depths differ by 3.0σ) |
| 2.460338 d | 24.62 | 0.805 | 5.221 | 0 |  (0 transits with data) |
| 0.6799347 d | 18.3 | 0.404 | 5.212 | 0 |  (0 transits with data) |
| 1.293943 d | 8.987 | 3.1 | 5.081 | 1042 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
