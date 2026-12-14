# Kepler-1117

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26583640 | 4 | 2 min | 67,792 | 2460313 to 2460559 |
| Kepler | kplr011403339 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1117 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 20.5) | — | 0.01058 +0.00032 −0.00033 | 88.85 +0.80 −1.00 | 0.249 +0.185 −0.172 | 12.29 +0.48 −0.79 | 2.900 +0.075 −0.072 | 112 +7 −7 | ok, 268 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 301 transits folded at one period: T0 2455696.07490 ± 0.00255, P 4.7903000 ± 0.000029 d, 111 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1117 b folded, Kepler](figures/Kepler-1117_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1117 b subtracted; 67,426 points over 246.343 d, white noise 11110 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.34. Listed: 66.65213 d (18150 ppm, SNR 8.622, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.65213 d | 18150 | 0.539 | 8.622 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (25039 and 11901 ppm): an eclipsing binary at 133.3043 d?) |
| 6.062467 d | 4129 | 0.715 | 5.625 | 14 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 38, 6.3σ; another planet's transit or a gap's edge?)) |
| 4.376002 d | 3078 | 0.824 | 5.522 | 20 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 52, 7.0σ; another planet's transit or a gap's edge?)) |
| 1.248069 d | 2049 | 0.47 | 5.415 | 76 | candidate |
| 3.76584 d | 2618 | 0.788 | 5.358 | 27 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 61, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1117 b subtracted; 64,597 points over 1459.45 d, white noise 183.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.75929 d | 150.1 | 0.877 | 6.109 | 0 |  (0 transits with data) |
| 4.24579 d | 54.81 | 0.822 | 5.787 | 0 |  (0 transits with data) |
| 6.480481 d | 38.31 | 2.72 | 5.772 | 202 | candidate (one transit deviates (epoch 220, 4.8σ; another planet's transit or a gap's edge?)) |
| 2.122881 d | 44.36 | 0.545 | 5.385 | 0 |  (0 transits with data) |
| 4.34507 d | 36.08 | 1.66 | 5.206 | 300 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

