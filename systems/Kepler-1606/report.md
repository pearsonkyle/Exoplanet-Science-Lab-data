# Kepler-1606

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158218731 | 3 | 2 min | 47,640 | 2460480 to 2460559 |
| Kepler | kplr007429240 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1606 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.73) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | folded (SNR 7.29) | — | 0.01759 +0.00140 −0.00124 | 89.86 +0.08 −0.06 | 0.423 +0.160 −0.216 | 168.78 +7.57 −6.99 | 8.209 +0.452 −0.714 | 310 +51 −42 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 8 transits folded at one period: T0 2455792.44084 ± 0.012, P 196.4374493 ± 0.00558 d, 295 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1606 b folded, Kepler](figures/Kepler-1606_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1606 b subtracted; 47,371 points over 79.3177 d, white noise 28550 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.81498 d | 33520 | 1.2 | 7.845 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 36.61378 d | 41760 | 1.14 | 7.11 | 1 |  (1 transit with data) |
| 25.09322 d | 42550 | 1.09 | 7.043 | 1 |  (1 transit with data) |
| 24.30066 d | 29820 | 1.17 | 6.883 | 2 | alias (single event: one transit carries 90% of the SNR²) |
| 28.8611 d | 24110 | 1.14 | 6.836 | 3 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1606 b subtracted; 64,561 points over 1459.45 d, white noise 357.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.08008 d | 237.5 | 1.11 | 6.235 | 12 | candidate (odd/even depths differ by 3.1σ (111 and 351 ppm): an eclipsing binary at 52.1602 d?) |
| 43.27733 d | 225.6 | 1.75 | 5.832 | 30 | candidate |
| 7.81688 d | 76.11 | 2.65 | 5.777 | 174 | candidate |
| 30.09625 d | 188.6 | 1.62 | 5.675 | 44 | candidate |
| 3.930536 d | 77.19 | 1.19 | 5.572 | 149 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

