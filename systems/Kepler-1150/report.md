# Kepler-1150

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27913639 | 6 | 2 min | 101,217 | 2460313 to 2460584 |
| Kepler | kplr011569782 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1150 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 4.13) | — | — | — | — | — | — | — | not run |
| Kepler | 479 | folded (SNR 21.1) | — | 0.01294 +0.00078 −0.00079 | 88.98 +0.71 −0.90 | 0.184 +0.157 −0.127 | 10.31 +0.40 −0.38 | 2.045 +0.085 −0.104 | 168 +21 −20 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 516 transits folded at one period: T0 2455694.54063 ± 0.00166, P 2.7878810 ± 0.000011 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1150 b folded, Kepler](figures/Kepler-1150_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1150 b subtracted; 100,673 points over 271.472 d, white noise 15930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.5. Listed: 96.63549 d (9225 ppm, SNR 9.109, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.63549 d | 9225 | 5.6 | 9.109 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?)) |
| 22.62372 d | 5648 | 3.19 | 6.732 | 5 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?)) |
| 16.67893 d | 4644 | 2.55 | 6.277 | 8 | candidate |
| 13.94715 d | 2943 | 3.75 | 6.015 | 12 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 7.6σ; another planet's transit or a gap's edge?)) |
| 17.02672 d | 3784 | 3.41 | 5.994 | 8 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 6.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1150 b subtracted; 64,555 points over 1459.45 d, white noise 263.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8552159 d | 57.35 | 0.316 | 5.678 | 0 |  (0 transits with data) |
| 2.504192 d | 61.03 | 0.648 | 5.075 | 0 |  (0 transits with data) |
| 1.843236 d | 48.31 | 0.738 | 5.016 | 0 |  (0 transits with data) |
| 0.7294604 d | 43.89 | 0.353 | 4.99 | 0 |  (0 transits with data) |
| 1.056478 d | 27.64 | 1.24 | 4.821 | 645 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

