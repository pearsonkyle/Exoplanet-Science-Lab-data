# Kepler-1489

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123312978 | 1 | 2 min | 15,522 | 2460313 to 2460340 |
| Kepler | kplr008409295 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1489 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 16 | folded (SNR 7.24) | — | 0.01598 +0.00109 −0.00113 | 89.30 +0.07 −0.07 | 0.747 +0.041 −0.054 | 61.14 +2.81 −2.59 | 7.086 +0.403 −0.390 | 255 +36 −35 | ok, 16 windows |

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455703.37597 ± 0.0103, P 82.2925565 ± 0.00202 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1489 b folded, Kepler](figures/Kepler-1489_b_kepler_fold.svg)

## Kepler-1489 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.16) | — | — | — | — | — | — | — | not run |
| Kepler | 1969 | not recovered (fold SNR 5.27) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.27; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1489 b, Kepler-1489 c subtracted; 15,420 points over 26.6653 d, white noise 17500 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.12796 d | 15570 | 1.55 | 6.223 | 3 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 11.27988 d | 11360 | 1.48 | 5.397 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.0σ (4008 and 17522 ppm): an eclipsing binary at 22.5598 d?) |
| 7.148207 d | 9079 | 1.76 | 5.383 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (3444 and 16287 ppm): an eclipsing binary at 14.2964 d?) |
| 2.383011 d | 3376 | 4.06 | 5.082 | 10 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch -1, 6.8σ; another planet's transit or a gap's edge?)) |
| 4.757579 d | 4215 | 4.33 | 5.018 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1489 b, Kepler-1489 c subtracted; 64,604 points over 1459.45 d, white noise 360.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.18116 d | 164.6 | 1.62 | 6.092 | 69 | candidate |
| 47.31184 d | 214.7 | 2.38 | 5.87 | 25 | candidate |
| 3.054593 d | 85.83 | 0.717 | 5.238 | 0 |  (0 transits with data) |
| 1.793729 d | 74.63 | 0.555 | 5.218 | 0 |  (0 transits with data) |
| 1.611619 d | 76.7 | 0.456 | 5.138 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

