# Kepler-1856

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27687265 | 4 | 2 min | 67,584 | 2460368 to 2460584 |
| Kepler | kplr012469800 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1856 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 1022 | folded (SNR 18.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1100 transits folded at one period: T0 2455694.06865 ± 0.0012, P 1.3020117 ± 0.0000037 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1856 b subtracted; 67,246 points over 216.64 d, white noise 30190 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.79539 d | 20490 | 1.25 | 6.256 | 3 | candidate |
| 33.31482 d | 22650 | 1.73 | 6.11 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 2.668391 d | 5043 | 1.32 | 5.436 | 35 | candidate |
| 5.336564 d | 7970 | 0.981 | 5.427 | 19 | alias |
| 3.650908 d | 6626 | 0.795 | 5.013 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1856 b subtracted; 64,594 points over 1459.45 d, white noise 543.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.14488 d | 401.5 | 3.91 | 7.647 | 18 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 2, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (251 and 600 ppm): an eclipsing binary at 140.2898 d?) |
| 76.64967 d | 502.7 | 2.48 | 7.342 | 17 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 2, 12.2σ; another planet's transit or a gap's edge?)) |
| 87.99477 d | 497.4 | 2.8 | 7.296 | 15 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 2, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (217 and 686 ppm): an eclipsing binary at 175.9895 d?) |
| 51.32359 d | 250.7 | 5.98 | 7.244 | 26 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (387 and 145 ppm): an eclipsing binary at 102.6472 d?) |
| 81.75978 d | 408.7 | 3.49 | 7.149 | 17 | threshold (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 2, 13.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

