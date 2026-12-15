# Kepler-1548

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158487028 | 2 | 2 min | 29,755 | 2460480 to 2460559 |
| Kepler | kplr009455677 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1548 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.24) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | folded (SNR 11.4) | — | 0.02070 +0.00098 −0.00105 | 89.84 +0.08 −0.06 | 0.392 +0.122 −0.182 | 142.34 +6.38 −6.92 | 6.298 +0.244 −0.252 | 428 +42 −42 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 12 transits folded at one period: T0 2455665.93160 ± 0.00578, P 124.8281443 ± 0.00171 d, 415 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1548 b folded, Kepler](figures/Kepler-1548_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1548 b subtracted; 29,591 points over 79.3179 d, white noise 30400 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.51. Listed: 19.64824 d (23490 ppm, SNR 9.349, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.11993 d | 48360 | 4.02 | 11.14 | 1 | threshold (1 transit with data; odd/even depths differ by 4.0σ (2741 and 48515 ppm): an eclipsing binary at 40.2399 d?) |
| 26.84133 d | 48010 | 3.7 | 11.13 | 2 | alias (single event: one transit carries 100% of the SNR²) |
| 17.86803 d | 48540 | 3.93 | 11.13 | 1 | alias (1 transit with data; odd/even depths differ by 6.2σ (7044 and 48417 ppm): an eclipsing binary at 35.7361 d?) |
| 23.68661 d | 47170 | 3.28 | 11.13 | 1 | alias (1 transit with data) |
| 17.62396 d | 24460 | 2.12 | 9.485 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (11591 and 47611 ppm): an eclipsing binary at 35.2479 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1548 b subtracted; 64,565 points over 1459.45 d, white noise 389.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.59794 d | 256.6 | 2.3 | 5.992 | 22 | candidate |
| 4.91909 d | 143.6 | 0.526 | 5.691 | 0 |  (0 transits with data) |
| 17.51761 d | 172.1 | 1.25 | 5.656 | 41 | candidate |
| 4.334408 d | 121.8 | 0.621 | 5.462 | 0 |  (0 transits with data) |
| 53.36104 d | 251.5 | 1.66 | 5.364 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

