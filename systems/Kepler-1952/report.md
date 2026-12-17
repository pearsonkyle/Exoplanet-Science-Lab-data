# Kepler-1952

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158635959 | 10 | 30 min, 2 min, 10 min | 144,724 | 2458683 to 2460559 |
| Kepler | kplr008087812 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1952 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 10.3) | — | 0.00794 +0.00038 −0.00039 | 89.43 +0.39 −0.52 | 0.242 +0.191 −0.166 | 24.08 +1.52 −1.69 | 8.336 +0.451 −0.410 | 63 +6 −6 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455700.06282 ± 0.0085, P 27.2103834 ± 0.000549 d, 60.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1952 b folded, Kepler](figures/Kepler-1952_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1952 b subtracted; 144,075 points over 1875.84 d, white noise 10200 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.65987 d | 18370 | 2.27 | 9.398 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 15, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (28982 and 9906 ppm): an eclipsing binary at 145.3197 d?) |
| 99.05299 d | 8917 | 8.01 | 8.754 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (13746 and 5192 ppm): an eclipsing binary at 198.1060 d?) |
| 90.85645 d | 9345 | 2.27 | 7.957 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 12, 6.5σ; another planet's transit or a gap's edge?)) |
| 60.57097 d | 9345 | 2.27 | 7.957 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 6.5σ; another planet's transit or a gap's edge?)) |
| 68.14226 d | 9211 | 2.27 | 7.867 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 16, 6.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1952 b subtracted; 64,554 points over 1459.45 d, white noise 153.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.32347 d | 104.2 | 1.75 | 6.005 | 28 | candidate |
| 19.80633 d | 46.2 | 3.04 | 5.492 | 68 | candidate |
| 12.11514 d | 60.85 | 1.1 | 5.492 | 24 | candidate |
| 3.136694 d | 35.9 | 0.76 | 5.373 | 0 |  (0 transits with data) |
| 18.84892 d | 41.07 | 3.52 | 5.269 | 70 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

