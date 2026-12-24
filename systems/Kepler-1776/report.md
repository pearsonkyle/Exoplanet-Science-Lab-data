# Kepler-1776

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159728250 | 9 | 30 min, 10 min, 2 min | 69,590 | 2458683 to 2460559 |
| Kepler | kplr010074466 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1776 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 34.9) | — | 0.02382 +0.00097 −0.00088 | 88.69 +0.06 −0.07 | 0.926 +0.008 −0.011 | 40.52 +1.66 −1.68 | 2.901 +0.084 −0.087 | 567 +47 −41 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455683.60861 ± 0.00229, P 35.0119924 ± 0.000191 d, 394 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1776 b folded, Kepler](figures/Kepler-1776_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1776 b subtracted; 69,219 points over 1875.84 d, white noise 4917 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Listed: 92.69227 d (10080 ppm, SNR 12.1, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.69227 d | 10080 | 3.36 | 12.1 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 90.62445 d | 10030 | 4.29 | 12.03 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 69.75346 d | 11460 | 1.55 | 11.02 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 65.65726 d | 7982 | 2.19 | 10.62 | 4 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 13.0) |
| 71.62672 d | 8343 | 1.85 | 10.47 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 15, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (1397 and 11197 ppm): an eclipsing binary at 143.2534 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1776 b subtracted; 64,601 points over 1459.45 d, white noise 140.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8248492 d | 23.37 | 0.491 | 5.789 | 0 |  (0 transits with data) |
| 9.444277 d | 49.79 | 1.19 | 5.695 | 61 | candidate |
| 79.50404 d | 89.28 | 3.22 | 5.571 | 15 | candidate |
| 20.3841 d | 46.75 | 2.63 | 5.538 | 67 | candidate |
| 22.77255 d | 61.63 | 1.73 | 5.519 | 58 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
