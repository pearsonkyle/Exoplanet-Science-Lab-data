# Kepler-1505

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137408775 | 9 | 30 min, 2 min | 149,338 | 2458683 to 2460559 |
| Kepler | kplr006364582 | 12 | 29 min | 48,549 | 2455003 to 2456391 |

## Kepler-1505 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 13.1) | — | 0.00999 +0.00048 −0.00044 | 89.28 +0.11 −0.11 | 0.595 +0.072 −0.078 | 47.09 +1.64 −1.51 | 4.094 +0.192 −0.248 | 100 +10 −9 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455711.98506 ± 0.00321, P 30.8607096 ± 0.000247 d, 97.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1505 b folded, Kepler](figures/Kepler-1505_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1505 b subtracted; 148,792 points over 1875.84 d, white noise 4604 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.40017 d | 34990 | 0.466 | 25.47 | 1 | threshold (1 transit with data) |
| 86.3114 d | 17830 | 0.67 | 21.49 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 8, -11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.2σ; odd/even depths differ by 15.1σ (29764 and 4590 ppm): an eclipsing binary at 172.6228 d?) |
| 78.40339 d | 17400 | 0.708 | 21.43 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 9, -11.0σ; another planet's transit or a gap's edge?)) |
| 87.45149 d | 14170 | 0.722 | 19.87 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 21, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.9σ; odd/even depths differ by 17.2σ (28628 and 3763 ppm): an eclipsing binary at 174.9030 d?) |
| 79.77968 d | 14380 | 0.722 | 19.54 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 9, -11.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1505 b subtracted; 48,387 points over 1388.15 d, white noise 99.35 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5667516 d | 5.002 | 4.59 | 5.737 | 1776 | alias |
| 56.47384 d | 81.48 | 1.67 | 5.624 | 18 | candidate (single event: one transit carries 54% of the SNR²) |
| 90.5429 d | 126.9 | 0.987 | 5.438 | 0 |  (0 transits with data) |
| 24.93264 d | 56.47 | 1.27 | 5.145 | 24 | candidate |
| 1.458124 d | 22.64 | 0.454 | 5.084 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

