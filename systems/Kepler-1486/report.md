# Kepler-1486

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159439931 | 3 | 2 min | 47,863 | 2460480 to 2460559 |
| Kepler | kplr009085563 | 14 | 29 min | 54,970 | 2455185 to 2456424 |

## Kepler-1486 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 8.61) | — | 0.01654 +0.00102 −0.00103 | 89.30 +0.20 −0.16 | 0.554 +0.090 −0.139 | 45.09 +3.18 −2.77 | 7.879 +0.415 −0.335 | 274 +35 −33 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455828.78402 ± 0.00961, P 54.6492730 ± 0.00147 d, 249 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1486 b folded, Kepler](figures/Kepler-1486_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1486 b subtracted; 47,591 points over 79.3181 d, white noise 32280 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.20727 d | 24770 | 4.99 | 7.128 | 1 |  (1 transit with data) |
| 33.78971 d | 13490 | 5.08 | 6.49 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 39.19612 d | 16860 | 3.66 | 6.425 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (8628 and 28674 ppm): an eclipsing binary at 78.3922 d?) |
| 26.69686 d | 12780 | 4.87 | 6.302 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (4471 and 19592 ppm): an eclipsing binary at 53.3937 d?) |
| 36.7945 d | 16980 | 3.3 | 6.147 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (8231 and 29995 ppm): an eclipsing binary at 73.5890 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1486 b subtracted; 54,789 points over 1238.54 d, white noise 442.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.229306 d | 194.8 | 0.96 | 5.878 | 0 |  (0 transits with data) |
| 9.973181 d | 230.7 | 0.675 | 5.836 | 0 |  (0 transits with data) |
| 74.4437 d | 257 | 3.28 | 5.374 | 16 | candidate |
| 21.43649 d | 141.7 | 3.26 | 5.229 | 52 | candidate |
| 2.920672 d | 106.9 | 0.74 | 5.173 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

