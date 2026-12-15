# Kepler-1721

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164527535 | 2 | 2 min | 30,645 | 2460480 to 2460559 |
| Kepler | kplr008934495 | 31 | 29 min, 59 s | 1,014,189 | 2454965 to 2456424 |

## Kepler-1721 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.8) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 78.7) | — | 0.02598 +0.00039 −0.00036 | 89.45 +0.38 −0.55 | 0.132 +0.128 −0.092 | 13.83 +0.26 −0.34 | 2.573 +0.038 −0.041 | 675 +20 −18 | ok, not converged, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 249 transits folded at one period: T0 2455693.86523 ± 0.00206, P 4.5923851 ± 0.0000225 d, 798 ppm in the fold.

Kepler fit: 100 of 200 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1721 b folded, Kepler](figures/Kepler-1721_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1721 b subtracted; 30,467 points over 79.3175 d, white noise 17740 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.41405 d | 19510 | 0.791 | 6.715 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 21.31483 d | 17900 | 0.886 | 6.69 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 2.695145 d | 7623 | 0.403 | 5.349 | 16 | candidate |
| 2.365687 d | 7357 | 0.351 | 5.225 | 19 | candidate |
| 0.6760214 d | 3257 | 0.444 | 4.787 | 64 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1721 b subtracted; 1,011,318 points over 1459.46 d, white noise 1519 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.06205 d | 615.4 | 0.46 | 6.848 | 10 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 25, 12.9σ; another planet's transit or a gap's edge?)) |
| 91.51363 d | 311.5 | 1.84 | 6.699 | 13 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 15, 7.4σ; another planet's transit or a gap's edge?)) |
| 69.01229 d | 362.7 | 1.22 | 6.589 | 12 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 21, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.0σ (669 and 111 ppm): an eclipsing binary at 138.0246 d?) |
| 94.44083 d | 471.7 | 0.798 | 6.267 | 8 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |
| 78.25326 d | 286.4 | 2.06 | 6.08 | 12 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 18, 9.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

