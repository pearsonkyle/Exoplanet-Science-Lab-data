# Kepler-745

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137307173 | 2 | 2 min | 35,578 | 2460313 to 2460367 |
| Kepler | kplr001432789 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-745 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | folded (SNR 17.9) | — | 0.01684 +0.00048 −0.00050 | 88.62 +0.89 −0.74 | 0.316 +0.141 −0.199 | 13.10 +0.54 −0.74 | 5.594 +0.119 −0.126 | 284 +16 −17 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 147 transits folded at one period: T0 2455694.48656 ± 0.00487, P 9.9314606 ± 0.000115 d, 263 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-745 b folded, Kepler](figures/Kepler-745_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-745 b subtracted; 35,386 points over 54.5767 d, white noise 34290 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.2682 d | 24400 | 1.89 | 8.074 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, 3.5σ; another planet's transit or a gap's edge?)) |
| 6.85016 d | 17180 | 1.95 | 7.174 | 7 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 2, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (8915 and 32559 ppm): an eclipsing binary at 13.7003 d?) |
| 11.17685 d | 18730 | 1.64 | 6.787 | 5 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (35698 and 7915 ppm): an eclipsing binary at 22.3537 d?) |
| 8.039373 d | 21230 | 1.47 | 6.765 | 5 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (29082 and 9484 ppm): an eclipsing binary at 16.0787 d?) |
| 12.0597 d | 21640 | 1.16 | 6.685 | 5 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (39345 and 11493 ppm): an eclipsing binary at 24.1194 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-745 b subtracted; 64,603 points over 1459.45 d, white noise 506.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.578313 d | 94.79 | 3.8 | 7.862 | 293 | threshold |
| 9.156874 d | 101 | 3.9 | 5.91 | 143 | alias |
| 8.808563 d | 226.7 | 0.742 | 5.855 | 0 |  (0 transits with data) |
| 13.73506 d | 120.7 | 3.82 | 5.828 | 100 | alias |
| 5.802114 d | 184.2 | 0.657 | 5.723 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

