# Kepler-613

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164407908 | 5 | 2 min | 82,005 | 2460313 to 2460559 |
| Kepler | kplr009570741 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-613 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 34.9) | — | 0.02048 +0.00055 −0.00050 | 89.37 +0.35 −0.28 | 0.312 +0.127 −0.171 | 28.50 +0.99 −1.24 | 4.101 +0.111 −0.112 | 420 +23 −20 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455687.50060 ± 0.0035, P 15.7797625 ± 0.000131 d, 430 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-613 b folded, Kepler](figures/Kepler-613_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-613 b subtracted; 81,563 points over 246.346 d, white noise 13610 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.22452 d | 14890 | 0.504 | 6.727 | 4 | alias (single event: one transit carries 64% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 4.2σ (27853 and 7973 ppm): an eclipsing binary at 60.4490 d?) |
| 13.72356 d | 7344 | 1.24 | 6.69 | 6 | candidate |
| 13.20269 d | 7678 | 0.955 | 6.547 | 7 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 13, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 23.88113 d | 7660 | 1.07 | 6.08 | 5 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 7, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (12153 and 2150 ppm): an eclipsing binary at 47.7623 d?) |
| 21.35527 d | 6188 | 1.21 | 5.993 | 7 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 8, 4.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-613 b subtracted; 64,547 points over 1459.45 d, white noise 284.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.03046 d | 244.9 | 1.12 | 7.262 | 9 | threshold |
| 66.42911 d | 183.5 | 2.8 | 6.369 | 22 | candidate |
| 5.284477 d | 86.38 | 0.939 | 5.786 | 0 |  (0 transits with data) |
| 9.309168 d | 115.7 | 0.923 | 5.718 | 0 |  (0 transits with data) |
| 11.73333 d | 94.24 | 1.57 | 5.481 | 106 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

