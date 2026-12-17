# Kepler-772

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137150277 | 6 | 30 min, 10 min, 2 min | 33,121 | 2458683 to 2460340 |
| Kepler | kplr003116412 | 17 | 29 min, 59 s | 105,800 | 2454965 to 2456424 |

## Kepler-772 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 28.2) | — | 0.01483 +0.00028 −0.00032 | 87.10 +0.28 −0.30 | 0.650 +0.038 −0.040 | 12.85 +0.51 −0.54 | 6.036 +0.069 −0.066 | 220 +8 −10 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455696.87537 ± 0.00519, P 12.9920262 ± 0.00016 d, 192 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-772 b folded, Kepler](figures/Kepler-772_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-772 b subtracted; 32,946 points over 1656.16 d, white noise 8853 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 34.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.67948 d | 78250 | 5.45 | 49.55 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 68.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.5σ; odd/even depths differ by 78.5σ (9021 and 300113 ppm): an eclipsing binary at 197.3590 d?) |
| 43.49897 d | 78450 | 5.45 | 48.95 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 68.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 78.8σ; odd/even depths differ by 78.8σ (6593 and 300113 ppm): an eclipsing binary at 86.9979 d?) |
| 77.01621 d | 75580 | 5.45 | 47.93 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 68.9σ; another planet's transit or a gap's edge?)) |
| 84.56974 d | 73240 | 5.45 | 47.63 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 70.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 79.6σ; odd/even depths differ by 79.6σ (7333 and 300113 ppm): an eclipsing binary at 169.1395 d?) |
| 68.71291 d | 73240 | 5.45 | 47.63 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 70.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-772 b subtracted; 105,467 points over 1459.45 d, white noise 208.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.091385 d | 41.32 | 0.455 | 5.852 | 28 | alias |
| 9.581388 d | 72.6 | 1.17 | 5.621 | 49 | candidate |
| 4.601429 d | 47.9 | 1.33 | 5.614 | 182 | candidate |
| 9.20264 d | 79.24 | 0.915 | 5.436 | 4 | alias |
| 1.420569 d | 27.47 | 1.15 | 5.391 | 306 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

