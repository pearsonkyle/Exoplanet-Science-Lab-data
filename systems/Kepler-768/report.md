# Kepler-768

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138568968 | 2 | 2 min | 36,771 | 2460313 to 2460367 |
| Kepler | kplr003245969 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-768 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 20.9) | — | 0.03011 +0.00106 −0.00116 | 88.59 +0.20 −0.18 | 0.648 +0.054 −0.068 | 26.20 +1.23 −1.14 | 2.668 +0.119 −0.124 | 907 +65 −69 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455699.73151 ± 0.00219, P 11.3910701 ± 0.0000593 d, 791 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-768 b folded, Kepler](figures/Kepler-768_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-768 b subtracted; 36,587 points over 54.5764 d, white noise 73860 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.81769 d | 40680 | 1.73 | 7.09 | 4 | candidate |
| 7.409567 d | 27150 | 1.89 | 6.573 | 7 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (13415 and 39004 ppm): an eclipsing binary at 14.8191 d?) |
| 9.77261 d | 29800 | 2.33 | 6.363 | 5 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 2, 3.6σ; another planet's transit or a gap's edge?)) |
| 3.706197 d | 21560 | 1.42 | 6.359 | 14 | candidate |
| 10.44223 d | 24750 | 3.31 | 6.21 | 5 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-768 b subtracted; 51,652 points over 1459.45 d, white noise 737.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.261474 d | 276.5 | 0.976 | 5.726 | 0 |  (0 transits with data) |
| 4.319637 d | 252.9 | 0.67 | 5.658 | 0 |  (0 transits with data) |
| 1.305799 d | 139.2 | 0.601 | 5.338 | 0 |  (0 transits with data) |
| 1.742839 d | 128.9 | 0.919 | 5.279 | 0 |  (0 transits with data) |
| 0.6379572 d | 146.6 | 0.256 | 5.258 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

