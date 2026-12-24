# K2-326

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422487869 | 3 | 2 min | 40,679 | 2459448 to 2460828 |
| K2 | ktwo246472939 | 1 | 29 min | 3,110 | 2457738 to 2457817 |

## K2-326 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| K2 | 53 | folded (SNR 10.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 63 transits folded at one period: T0 2457777.93121 ± 0.0012, P 1.2546736 ± 0.0000664 d, 1440 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-326 b subtracted; 40,484 points over 1380.44 d, white noise 15630 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.199274 d | 4292 | 0.386 | 5.876 | 48 | unstable |
| 0.5213919 d | 2541 | 0.409 | 5.42 | 109 | alias |
| 1.677931 d | 5798 | 0.232 | 5.301 | 36 | candidate |
| 7.904034 d | 5761 | 1.04 | 5.029 | 8 | candidate |
| 3.950308 d | 5261 | 0.731 | 4.991 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-326 b subtracted; 2,931 points over 78.5805 d, white noise 882.6 ppm; periods 0.5 to 39.29 d; the periodogram's noise floor is SNR 17. Listed: 35.7217 d (29780 ppm, SNR 52.97, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.07316 d | 30180 | 2.22 | 68.89 | 3 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 560.6; odd/even depths differ by 31.4σ; odd/even depths differ by 35.1σ (15086 and 45642 ppm): an eclipsing binary at 48.1463 d?; odd/even transits offset by -26.2 min (21.6σ): an eccentric eclipsing binary at 48.1463 d?) |
| 20.72189 d | 28450 | 3.49 | 65.09 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 617.1; odd/even depths differ by 31.2σ; odd/even depths differ by 30.8σ (13079 and 40302 ppm): an eclipsing binary at 41.4438 d?) |
| 30.62958 d | 28980 | 3.86 | 63.24 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, -26.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.5σ; odd/even depths differ by 15.1σ (17498 and 38645 ppm): an eclipsing binary at 61.2592 d?; odd/even transits offset by 125.5 min (51.1σ): an eccentric eclipsing binary at 61.2592 d?; secondary eclipse at phase 0.027, 28% of the transit's depth (SNR 22.3): a companion that bright is a star (eclipsing binary)) |
| 18.05352 d | 22270 | 2.81 | 56.77 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 635.1; odd/even depths differ by 20.1σ; odd/even depths differ by 28.5σ (6383 and 29439 ppm): an eclipsing binary at 36.1070 d?; odd/even transits offset by -107.2 min (42.6σ): an eccentric eclipsing binary at 36.1070 d?) |
| 14.4381 d | 25790 | 1.78 | 55.95 | 4 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 554.6; odd/even depths differ by 15.9σ; odd/even depths differ by 16.1σ (17746 and 32571 ppm): an eclipsing binary at 28.8762 d?) |

![Periodogram, K2](figures/residual_k2.svg)
