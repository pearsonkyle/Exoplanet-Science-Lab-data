# Kepler-1115

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138960099 | 8 | 30 min, 2 min | 131,102 | 2458683 to 2460559 |
| Kepler | kplr005022828 | 15 | 29 min | 52,283 | 2454954 to 2456424 |

## Kepler-1115 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 22.9) | — | 0.00877 +0.00025 −0.00024 | 89.13 +0.58 −0.64 | 0.363 +0.196 −0.237 | 23.81 +1.51 −2.65 | 7.108 +0.116 −0.144 | 77 +4 −4 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455683.83471 ± 0.00684, P 23.5538702 ± 0.000379 d, 67.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1115 b folded, Kepler](figures/Kepler-1115_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1115 b subtracted; 130,656 points over 1875.84 d, white noise 3796 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.06181 d | 65500 | 2.24 | 39.31 | 1 | threshold (1 transit with data; odd/even depths differ by 29.2σ (4379 and 65066 ppm): an eclipsing binary at 198.1236 d?; odd/even transits offset by 73.4 min (4.5σ): an eccentric eclipsing binary at 198.1236 d?) |
| 82.71594 d | 15550 | 2.41 | 21.21 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.3σ; odd/even depths differ by 32.7σ (3006 and 61687 ppm): an eclipsing binary at 165.4319 d?) |
| 66.78187 d | 15370 | 2.41 | 20.93 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.4σ; odd/even depths differ by 33.3σ (2598 and 63291 ppm): an eclipsing binary at 133.5637 d?) |
| 96.10253 d | 16610 | 1.88 | 20.78 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.8σ; odd/even depths differ by 34.6σ (2540 and 69057 ppm): an eclipsing binary at 192.2051 d?) |
| 69.42757 d | 14350 | 2.41 | 20.18 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1115 b subtracted; 52,095 points over 1470.42 d, white noise 63.67 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9435472 d | 12.88 | 4.87 | 15.96 | 1146 | threshold (secondary eclipse at phase 0.538, 84% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 1.415333 d | 14.44 | 4.06 | 12.79 | 766 | threshold (secondary eclipse at phase 0.657, 86% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |
| 1.887161 d | 13.45 | 4.65 | 11.39 | 574 | alias (secondary eclipse at phase 0.496, 95% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 2.358826 d | 13.37 | 5.21 | 10.98 | 456 | threshold (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.598, 95% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 2.830627 d | 15.06 | 4.14 | 9.546 | 382 | alias (secondary eclipse at phase 0.497, 90% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

